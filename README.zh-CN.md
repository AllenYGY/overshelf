<div align="center">

# OverShelf

### 官方 macOS 发行渠道

OverShelf 是一款原生 macOS 顶部抽屉，可快速访问剪贴板历史、临时文件、笔记、待办和文件夹快捷方式。

[![下载](https://img.shields.io/badge/下载-macOS-FFC107?style=for-the-badge&logo=apple&logoColor=black)](https://github.com/AllenYGY/overshelf/releases/latest)
[![Homebrew](https://img.shields.io/badge/Homebrew-brew%20install-FBB040?style=for-the-badge&logo=homebrew&logoColor=white)](#使用-homebrew-安装)

</div>

## 闭源发行

OverShelf 是专有闭源软件。本仓库是官方公开产品页和安装包发行渠道，**不包含任何应用源码**。请从 [Releases](https://github.com/AllenYGY/overshelf/releases) 下载应用安装包。

## 下载

从[最新 Release](https://github.com/AllenYGY/overshelf/releases/latest) 下载 `OverShelf-*.zip` 或 `.dmg`，如有需要将 `OverShelf.app` 移到“应用程序”文件夹。

### 系统要求

- macOS 14.0（Sonoma）或更高版本
- Apple Silicon（`arm64`）

当前 App 使用 ad-hoc 签名，尚未公证。首次启动时，macOS 可能要求在 Finder 中右键选择**打开**，或在“系统设置 > 隐私与安全性”中批准打开。

## 使用 Homebrew 安装

```bash
brew tap ALLENYGY/tap
brew install --cask overshelf
```

升级：

```bash
brew upgrade --cask overshelf
```

## 发行信息

每个 Release 页面包含安装包与发行说明。Homebrew 会用官方 cask 中发布的 SHA-256 校验下载包。

- [最新版本](https://github.com/AllenYGY/overshelf/releases/latest)
- [全部版本](https://github.com/AllenYGY/overshelf/releases)
- [安装指南](docs/INSTALL.md)
- [发行策略](docs/RELEASES.md)

## 支持

安装或产品使用问题可通过 [GitHub Issues](https://github.com/AllenYGY/overshelf/issues) 提交。请勿附上个人文件、剪贴板内容或其他隐私数据。

## 许可证

OverShelf 是专有软件；二进制使用和分发条款请见 [LICENSE](LICENSE)。OverShelf 的名称、图标和品牌由版权所有者保留。
