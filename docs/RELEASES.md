# Release policy

This repository publishes official OverShelf binary releases only. It does not publish application source code.

## What a release contains

- A versioned macOS `.zip` and/or `.dmg` package
- Release notes on the corresponding GitHub Release page
- A SHA-256 digest for each uploaded GitHub asset

## Verification

Homebrew uses the SHA-256 recorded in `ALLENYGY/tap/overshelf`. If you download manually, GitHub displays the SHA-256 digest for each release asset.

## Source archives

GitHub automatically provides `Source code (zip)` and `Source code (tar.gz)` links for tags. In this distribution repository, those archives contain only the public installation and release documentation; they do not contain OverShelf application source code.
