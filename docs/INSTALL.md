# Installation guide

## Download from GitHub Releases

1. Open the [latest release](https://github.com/AllenYGY/overshelf/releases/latest).
2. Download the matching `OverShelf-*.zip` or `.dmg` asset.
3. Extract the archive if necessary and move `OverShelf.app` to `/Applications`.
4. Start OverShelf from Applications.

The app requires macOS 14.0 or newer and Apple Silicon (`arm64`).

## Homebrew

```bash
brew tap ALLENYGY/tap
brew install --cask overshelf
```

```bash
brew upgrade --cask overshelf
brew uninstall --cask overshelf
```

## First-launch notice

OverShelf is ad-hoc signed and is not currently notarized. If macOS blocks the initial launch, use Finder to control-click the app and choose **Open**, or approve it under **System Settings > Privacy & Security**.
