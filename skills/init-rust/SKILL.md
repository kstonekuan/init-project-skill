---
name: init-rust
description: Generate opinionated Rust project config files (Cargo.toml with pedantic clippy lints, a fast-linker .cargo/config.toml) plus build-performance setup advice, for use with init-project
---

# init-rust

Generate Rust tooling configuration files for a new project. This skill is used by the `init-project` skill but can also be used standalone.

## Files to Generate

1. Copy `assets/Cargo.toml` into the target directory and substitute `<project-or-subdirectory-name>` with the actual project (or subdirectory) name. It ships pedantic clippy lints plus tuned `dev`/`release` profiles (thin debug info; LTO + `codegen-units = 1` + `strip` + `panic = "abort"` for release). Profiles only take effect in a workspace-root manifest — if you're initialising a workspace *member*, move the two `[profile.*]` tables to the root `Cargo.toml`.
2. Copy `assets/cargo-config.toml` to `.cargo/config.toml` at the project (or workspace) root. It configures **mold** on Linux and normalizes target paths for optional sccache reuse. Skip this file for a workspace member — a single `.cargo/config.toml` at the root covers the whole workspace.

3. Copy `assets/clippy.toml` to `clippy.toml` at the workspace root.

4. Copy `assets/deny.toml` to `deny.toml` at the workspace root. Keep architectural bans empty during setup; populate them as the project establishes dependency boundaries. Wire `cargo deny check bans` into Rust CI checks when CI is generated.

5. If no Rust target exists, create `src/main.rs` containing `fn main() {}`. For a requested library, create `src/lib.rs` instead. Preserve existing source files.

## Validation

Install `cargo-machete` with `cargo install cargo-machete --version 0.9.2 --locked` and `cargo-deny` with `cargo install cargo-deny --version 0.20.2 --locked` and run the Rust commands in the generated CONTRIBUTING.md. When used standalone, run `cargo fmt`, `cargo machete --with-metadata --skip-target-dir`, `cargo deny check bans`, and `cargo clippy --workspace --all-targets --all-features -- -D warnings`.

For a workspace, put the shared lint table under `[workspace.lints.clippy]` and add `[lints] workspace = true` to every member. Keep invariant exceptions local with an explanatory `reason`. Scope test-only allowances for immediate assertion failures to test modules or test targets; do not allow them across production code. Machete exceptions belong in the owning package's metadata and need a concrete justification.

## Build performance

These are the highest-leverage, low-effort speedups for Rust. The two levers are **caching compilation** (sccache) and **faster linking** (mold) — they're complementary: sccache skips recompiling unchanged crates, mold speeds up the link that happens even on a full cache hit.

### Faster linking — mold (Linux only)

Shipped in `assets/cargo-config.toml`, scoped to `x86_64/aarch64-unknown-linux-gnu`. mold is ~3-10x faster than GNU `ld` on large dependency graphs, and linking is exactly what sccache can't cache. Contributors on Linux (and CI/Docker Linux stages) must install mold: `apt-get install mold` / `dnf install mold` / `pacman -S mold`.

**macOS:** deliberately not configured. mold cannot link Mach-O (its macOS port `sold` was discontinued), and Apple's default linker (`ld-prime`, Xcode 15+) is already fast. Do **not** set a global `-fuse-ld=mold` — it will break native macOS builds. If you want a faster-than-default linker on older macOS, `lld` (`brew install llvm`, then `-fuse-ld=lld`) is the option, but on current Xcode the default is fine.

### Incremental builds and shared caching

Keep Cargo's profile defaults so local workspace edits use incremental compilation.
Cargo resolves the template’s `SCCACHE_BASEDIRS` to the absolute path of the workspace’s `target/` directory.
Preserve any existing `[env]` entries. Keep the compiler wrapper optional and
leave credentials and machine paths out of the repository.

For developers who want caching, recommend sccache 0.21.0 or newer. Install
with `cargo install sccache --version 0.21.0 --locked` or a verified release
binary. Merge the following setting into the user's `~/.cargo/config.toml`
when requested.

```toml
[build]
rustc-wrapper = "sccache"
```

Leave `build.incremental` unset. sccache passes incremental compilations to
rustc and caches eligible dependencies. For ephemeral builders with a shared
cache, benchmark `CARGO_INCREMENTAL=0` in that job. Use separate target
directories per checkout. If overriding `CARGO_TARGET_DIR`, set
`SCCACHE_BASEDIRS` to its absolute path. Keep source paths out of that list.

For a shared GCS cache, set `SCCACHE_GCS_BUCKET` and configure credentials
outside the repository. Use `SCCACHE_GCS_RW_MODE=READ_WRITE` for trusted
writers and read-only access for other clients. Restart the sccache server
after changing its backend settings.

Check `sccache --show-stats` before and after a second clean checkout and
measure a warm rebuild after an edit. Configure remote storage outside the
repository. See the [sccache configuration guide](https://github.com/mozilla/sccache/blob/v0.21.0/docs/Configuration.md).

### Release/dev profiles (shipped in Cargo.toml)

- `dev`: `debug = "line-tables-only"` keeps stack traces and panic locations but drops variable-level info, shrinking `target/` ~50-70%. Bump to `debug = true` per-project if you need full interactive debugging. (Optional extra on Linux/macOS: `split-debuginfo = "unpacked"`; omitted from the default because it's unsupported on some Windows setups.)
- `release`: `lto = true`, `codegen-units = 1`, `strip = true`, `panic = "abort"`. Note `panic = "abort"` disables `catch_unwind` and `cargo test --release` (plain `cargo test` is unaffected).

## Supply-chain protection

Cargo has no native minimum-release-age setting equivalent to pnpm's `minimumReleaseAge` or uv's `exclude-newer`. There is no opinionated default to ship here. The scaffold runs only `cargo deny check bans`; advisory, license and source policies can be enabled separately when requested.
