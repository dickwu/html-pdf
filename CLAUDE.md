# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

One Rust crate that ext-php-rs builds into the PHP extension `ironpress_php`: a cdylib, with no binary to run and no composer package.

- Layout, CSS and font rendering live in the `ironpages` crate (crates.io, source in `dickwu/ironpages`). Fix rendering bugs there, release it, then bump it here. This repo owns the PHP API (`src/lib.rs`) and the `lopdf`-based `PdfStamper` and `PdfMerger`.
- The engine was renamed from `ironpress`; the PHP API was not, on purpose. Keep the `ironpress_php`, `ironpress_*` and `Ironpress\` names.
- Never add browser, wkhtmltopdf, Chromium, Playwright or Puppeteer dependencies. Remote URL loading stays behind the opt-in `remote` Cargo feature.

## Verify before claiming anything works

These are the steps of `.github/workflows/ci.yml`, stopping at the first failure. Before a push, run `cargo update` first and review the lock diff (see Dependencies), so that they test the `Cargo.lock` you push. On Linux the extension ends in `.so`, and the `cargo php` line needs a `CFLAGS=-O2` prefix.

```sh
ruby tests/homebrew_formula_test.rb &&
cargo fmt --check &&
cargo clippy --locked --all-targets --all-features -- -D warnings &&
cargo test --locked --all-targets --all-features &&
cargo build --locked --release &&
(for t in smoke options stamper merge fonts-viewer; do php -n -d extension=./target/release/libironpress_php.dylib tests/$t.php || exit 1; done) &&
cargo php stubs -o /tmp/ironpress_php.stub.php &&
diff -u ironpress_php.stub.php /tmp/ironpress_php.stub.php
```

- `php -n` is required. Without it PHP keeps the Homebrew copy that `conf.d` loads, warns "already loaded", and tests that copy instead of your build.
- `Unable to find libclang` with `incompatible architecture` on Apple Silicon means rustup defaults to x86_64. Prefix cargo with `RUSTUP_TOOLCHAIN=stable-aarch64-apple-darwin`.
- To build for another PHP, set both `PHP` and `PHP_CONFIG`, and run the tests with that same PHP. With `PHP_CONFIG` alone, ext-php-rs mixes two PHP versions and fails to compile.
- Clippy is `pedantic` and CI fails on any warning. Backtick identifiers in doc comments (`clippy::doc_markdown`).
- Doc comments on exported PHP items become the stub's docblocks. After changing one, run `cargo php stubs -o ironpress_php.stub.php` and commit the result.
- Exception messages are contract: `tests/*.php` match substrings of them. Change a message and its test in the same commit.
- A new PHP test must be added to both `ci.yml` and `release.yml`.
- CI does not run `tests/merge-matrix.php` (setup in README). Run it after changing `src/merger.rs` or bumping `lopdf`; it must end with `ALL PASS`.

## Dependencies

- `ironpages = "2.1"` floats: `cargo update` can bring in a newer 2.x that moves page breaks. Check the `Cargo.lock` diff and name the new engine version in the commit.
- To try an unreleased engine, build without `--locked` and with `--config 'patch.crates-io.ironpages.path="../ironpages"'`, then restore `Cargo.lock`. Never commit a path dependency: CI and the Homebrew formula build from this repo alone.
- `ext-php-rs` is pinned with `=`, and each release needs its matching `cargo-php`: 0.16.5 needs 0.2.3, the version that `ci.yml` and README install. Check `cargo php --version` before trusting the stub step. A mismatch can pass on macOS and fail only on Linux with `undefined symbol`, so check the Ubuntu job after pushing.
- Bump `ext-php-rs` in its own commit, together with the `cargo-php` pins. If installing `cargo-php` on macOS fails on unresolved PHP symbols, add the `RUSTFLAGS` shown in `ci.yml`.
- When a new ext-php-rs accepts a newer PHP, raise `MAX_SUPPORTED_PHP` in `scripts/generate-homebrew-formula.sh`, its Ruby test and README.

## Git workflow

- Commit directly to `main`; there are no PRs. Releases are cut from `main`, the only long-lived branch. The old 0.2.x line survives only as the `v0.2.5` tag: do not revive it unless asked.
- Use Conventional Commits, except for engine updates: `Update ironpages to X.Y.Z`, plus `; bump A.B.C` when it ships in a release. Bodies say what changes for PHP callers and why, and name the downstream consumer or ticket if there is one.
- Bump `version` in `Cargo.toml` only when asked, in the commit that ships the change. Refresh `Cargo.lock` with it, or every `--locked` step fails.
- Create `vX.Y.Z` tags only when asked and never push them. A pushed tag runs `release.yml`, which publishes the GitHub release and overwrites `Formula/html-pdf.rb` in `dickwu/homebrew-tap`.
