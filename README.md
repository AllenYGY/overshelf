<div align="center">

# OverShelf

### Official macOS releases

OverShelf is a native macOS top-edge drawer for clipboard history, temporary files, notes, todos, and folder shortcuts.

[![Download](https://img.shields.io/badge/Download-for%20macOS-FFC107?style=for-the-badge&logo=apple&logoColor=black)](https://github.com/AllenYGY/overshelf/releases/latest)
[![Homebrew](https://img.shields.io/badge/Homebrew-brew%20install-FBB040?style=for-the-badge&logo=homebrew&logoColor=white)](#install-with-homebrew)

</div>

## Closed-source distribution

OverShelf is proprietary, closed-source software. This repository is the official public product page and binary release channel; it intentionally contains **no application source code**. The downloadable app packages are available from [Releases](https://github.com/AllenYGY/overshelf/releases).

## Download

Download the latest `OverShelf-*.zip` or `.dmg` package from [the latest release](https://github.com/AllenYGY/overshelf/releases/latest), then move `OverShelf.app` to Applications if desired.

### Requirements

- macOS 14.0 (Sonoma) or later
- Apple Silicon (`arm64`)

The app is ad-hoc signed and is not currently notarized. On first launch, macOS may require **Open** from Finder or approval under **System Settings > Privacy & Security**.

## Install with Homebrew

```bash
brew tap ALLENYGY/tap
brew install --cask overshelf
```

To upgrade later:

```bash
brew upgrade --cask overshelf
```

## Release information

Each release page contains the installation assets and release notes. Homebrew verifies downloads with the SHA-256 value published in the official cask.

- [Latest release](https://github.com/AllenYGY/overshelf/releases/latest)
- [All releases](https://github.com/AllenYGY/overshelf/releases)
- [Installation guide](docs/INSTALL.md)
- [Release policy](docs/RELEASES.md)

## Support

Use [GitHub Issues](https://github.com/AllenYGY/overshelf/issues) for installation and product-support reports. Do not attach private data, clipboard content, or personal files.

## License

OverShelf is proprietary software. See [LICENSE](LICENSE) for the binary-use and distribution terms. The OverShelf name, icon, and branding are reserved by the copyright holder.
