# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

One Rust crate (`ironpress-php`, edition 2024, MSRV 1.88) built with ext-php-rs into the PHP extension `ironpress_php`. It is a cdylib: there is no binary (`cargo run` is meaningless) and no composer package. PHP in this repo is only the smoke tests in `tests/*.php` and the generated IDE stub `ironpress_php.stub.php`. Never add browser, wkhtmltopdf, Chromium, Playwright or Puppeteer dependencies; remote URL loading stays behind the opt-in `remote` Cargo feature.

## Verify before claiming anything works

Run `/ci-local`. It mirrors `.github/workflows/ci.yml` and also runs `tests/stamper.php`, which CI does not. By hand:

```sh
ruby tests/homebrew_formula_test.rb
cargo fmt --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked --all-targets --all-features
cargo build --locked --release
php -n -d extension=./target/release/libironpress_php.dylib tests/smoke.php    # .so on Linux
php -n -d extension=./target/release/libironpress_php.dylib tests/options.php
php -n -d extension=./target/release/libironpress_php.dylib tests/stamper.php
cargo php stubs -o /tmp/ironpress_php.stub.php && diff -u ironpress_php.stub.php /tmp/ironpress_php.stub.php
```

- `php -n` is required. The Homebrew-installed extension auto-loads from `conf.d`; without `-n` PHP reports "already loaded" and the tests silently run against the installed copy instead of your build.
- Clippy is `pedantic` with `-D warnings`, so every warning fails CI. Backtick identifiers in doc comments (`clippy::doc_markdown`).
- Doc comments on `#[php_function]` and `#[php_impl]` items become the stub docblocks. After touching any of them, run `cargo php stubs -o ironpress_php.stub.php` and commit the stub; CI diffs it, and a stale stub once kept CI red for seven weeks. `cargo-php` must be exactly 0.1.21 (macOS install command is in README).
- Exception message text is contract: `tests/*.php` match substrings such as `Unknown page size`, `cannot parse PDF` and `does not fit`. Change a message and its test in the same commit.
- The built extension loads only into the PHP whose `php-config` built it (API version and ZTS must match). Set `PHP_CONFIG` to target another PHP.

## Dependencies

- `ironpress_core` is a git dependency on a fork branch; the exact commit lives only in `Cargo.lock`. Bump it with `/bump-engine` (`cargo update -p ironpress`) and cite the new short SHA in the commit subject.
- Run `cargo update` before every push. CI builds with `--locked` and fails on a stale lock. `cargo update` also advances the ironpress pin to the branch head, so review the Cargo.lock diff and mention the SHA.
- `ext-php-rs` is pinned with `=`. Bump it in its own commit and confirm `cargo php stubs` still reproduces the tracked stub.

## Git workflow

- Commit directly to `main`; there are no PRs. Conventional Commits: `feat:`, `fix(homebrew):`, `chore(deps):`, `chore:`, `test:`, `docs:`. Bodies say why and cite ironpress short SHAs and downstream consumers (GFIT, gwd tickets) when relevant.
- `release/0.2.x` is the production line (engine fork `main@3b49c6a`). Fixes move between it and `main` with `git cherry-pick -x` (`/backport`). Its engine pin differs, so rebuild and rerun the PHP tests there after picking.
- The version lives only in `Cargo.toml`. Bump it and create the `vX.Y.Z` tag only when asked (`/bump-release`), subject `chore: bump X.Y.Z — <reason> (<ironpress sha>)`; feature releases fold the bump into the `feat:` commit. Never push tags: pushing `vX.Y.Z` runs `.github/workflows/release.yml`, which publishes the GitHub release and overwrites `Formula/html-pdf.rb` in `dickwu/homebrew-tap`.
