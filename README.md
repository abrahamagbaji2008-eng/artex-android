<div align="center">

# ARTEX Android

**Run ARTEX on your Android device. The Go backend, PostgreSQL database, Python runtime, and Bash are packaged in one APK.**

[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#requirements)
[![APK](https://img.shields.io/badge/APK-self--contained-4A5568?style=flat-square)](#architecture)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.webp">
  <img src="docs/images/banner-light.webp" alt="ARTEX Android interface" width="100%">
</picture>

</div>

## Overview

ARTEX is an AI-assisted autonomous penetration-testing system. This Android wrapper runs the backend locally on the device and opens its interface in an embedded WebView.

```
ARTEX Go backend
PostgreSQL 18.6
Python 3.14 + supporting packages
Bash + readline / ncurses / iconv
             |
       Runs on the phone
             |
 WebView: http://127.0.0.1:8787
```

The Android wrapper does not require a separate server or Docker daemon. Network access is still required for features that download tools, skills, or other remote resources.

## Requirements

- Android 8.0 or later (the declared minimum SDK is API 24).
- ARM64 device/runtime for the bundled native components.
- Sufficient free internal storage for the APK, extracted runtimes, PostgreSQL data, and optional tools. The post-install footprint is larger than the APK.
- Internet access for on-demand downloads and online AI/provider features.

## Installation

Download a verified APK from this repository's **Actions** artifact or Releases when one is published. Do not install an unverified build from an unknown source.

## Main controls

| Gesture or action | Function |
|---|---|
| Two-finger swipe left | Open the side panel for backup/restore, tool management, and skills |
| Two-finger swipe right | Open the web app sidebar |
| Android Back | Navigate backward in the web app; press again to exit when at the root |
| Same Wi-Fi network | The local service may be reachable at `http://<phone-ip>:8787`, subject to device/network configuration |

See [Usage](docs/USAGE.md) for the complete guide.

## Tools

External tools are stored separately and downloaded on demand with SHA-256 verification. This keeps the base APK smaller and allows individual tools to be updated independently.

## Development

- [Build instructions](docs/BUILD.md)
- [Android adaptation notes](docs/ADAPTATION.md)
- [Huawei Y6 Prime 2018 compatibility audit](docs/DEVICE_COMPATIBILITY.md)

## Upstream and preservation

This repository is a derivative of [Srysfu/artex-android](https://github.com/Srysfu/artex-android). The Android wrapper is intended to preserve the upstream ARTEX behavior and architecture. Changes should be limited to localization, Android compatibility, diagnostics, and build reliability unless a separately reviewed change is explicitly approved.

The ARTEX backend and frontend retain their respective upstream ownership and licensing. Review upstream notices before redistributing builds.
