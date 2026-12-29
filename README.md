<h1 align="center">
  <img align="top" width="44" src="https://raw.githubusercontent.com/TerminusDeus/aionui-linux-release/refs/heads/main/assets/logo44.png">
  <span>AionUi Linux Releases</span>
</h1>


<p align="center">
  <a href="https://github.com/TerminusDeus/aionui-linux-release/releases/latest" target="_blank"><img alt="release" src="https://img.shields.io/github/v/release/TerminusDeus/aionui-linux-release?label=release&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
  <a href="https://github.com/TerminusDeus/aionui-linux-release/actions/workflows/release.yml" target="_blank"><img alt="build" src="https://img.shields.io/github/actions/workflow/status/TerminusDeus/aionui-linux-release/release.yml?branch=main&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
</p>

## Overview

GitHub Action that converts the latest **AionUi** (`https://www.aionui.com/`) Linux `linux-amd64.deb` package into a portable **AnyLinux AppImage** and publishes it as a GitHub Release.

## Why?

AionUi on Linux:
- ❌ Only ships a `.deb` package for `amd64`
- ❌ Doesn't auto-update on Linux
- ❌ Doesn't provide a fixed versioned download URL

This makes it hard for Linux users to keep AionUi up to date, so this action solves that by:
- Fetching the latest version from the [AUR RPC v5 API](https://aur.archlinux.org/rpc/?v=5&type=info&arg[]=aionui)
- Resolving and validating the upstream `.deb` download at `static.aionui.com`
- Checking if that version already exists as a GitHub release
- If not, extracting the `.deb`, converting it to a self-contained AnyLinux AppImage with [`quick-sharun`](https://pkgforge-dev.github.io/Anylinux-AppImages/HOW-TO-MAKE-THESE.html), generating a SHA256 checksum, and publishing a release

Linux users can then update via GitHub releases, scripts, or AppImage managers using a consistent URL.

## Available Downloads

Each release includes:
- **x86_64 (AMD/Intel AppImage)**: `AionUi-<VERSION>-x86_64.AppImage`
- **SHA256 checksum**: `AionUi-<VERSION>-x86_64.AppImage.sha256`

> Only Linux `x86_64` AnyLinux AppImage builds are published. ARM64 and ARMv7 are not supported.

## Install & Update with `bin`

Install and track the latest AionUi AppImage via the [`bin`](https://github.com/marcosnils/bin) CLI:

```bash
bin install -a https://github.com/TerminusDeus/aionui-linux-release
```

Update to the latest release:

```bash
bin update aionui.appimage
```

## Setup Auto Updates with Gear Lever

To automate updates for your AionUi AppImage on Linux, use [Gear Lever](https://github.com/mijorus/gearlever). It supports update sources like GitHub releases and static URLs.

- **x86_64 (AppImage)**
  ```
  https://github.com/TerminusDeus/aionui-linux-release/releases/download/*/AionUi-*-x86_64.AppImage
  ```

This URL will allow automatic fetching of the latest releases. For more detailed instructions, refer to the [update guide](https://mijorus.it/posts/gearlever/update-url-info/).

## Linux Runtime Notes

- The AppImage is `x86_64` only.
- Built as an **AnyLinux AppImage** (`uruntime` + `sharun`), so it runs on `x86_64` systems without requiring `libfuse2` or host `glibc` dependencies (falling back automatically to user namespaces or extraction if FUSE is unavailable).
- If sandbox issues occur on some distributions, launch with `--no-sandbox`.

## 📅 Release Status
- **⏳ Last Released On**: 2026-12-29 00:06:20 UTC
- **🔄 Last Run**: 2026-12-29 00:06:20 UTC
