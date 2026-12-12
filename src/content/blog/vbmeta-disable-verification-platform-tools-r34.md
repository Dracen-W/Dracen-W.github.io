---
title: "Disabling vbmeta Verification on Older Devices (Platform-Tools r34.0.4)"
description: "Newer Android SDK Platform-Tools versions can fail when disabling AVB verification on older devices like Redmi Note 9 (merlinx). Using r34.0.4 avoids the issue."
publishDate: 2026-12-11
tags: ["android", "fastboot", "merlinx", "troubleshooting"]
language: "English"
---

When flashing a custom boot image, GSI, or kernel on older Android devices such as the **Redmi Note 9 (`merlinx`, MT6768)**, one of the first steps is disabling Android Verified Boot (AVB) verification on `vbmeta`:

```bash
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img

```

## The Problem

With newer releases of Android SDK Platform-Tools (`fastboot`), this command frequently fails on older `vbmeta` images (typically showing up as `Failed to find AVB_MAGIC at offset: 0` when parsing/patching the stock `vbmeta` header) even though the exact same `vbmeta.img` and device bootloader previously worked without issue.

## Quick Fix: Use Platform-Tools `r34.0.4`

Instead of debugging the bootloader or repacking images manually, switching to **Android SDK Platform-Tools `r34.0.4`** resolves the compatibility regression immediately:

* **macOS:** [platform-tools_r34.0.4-darwin.zip](https://dl.google.com/android/repository/platform-tools_r34.0.4-darwin.zip)
* **Linux:** [platform-tools_r34.0.4-linux.zip](https://dl.google.com/android/repository/platform-tools_r34.0.4-linux.zip)
* **Windows:** [platform-tools_r34.0.4-windows.zip](https://dl.google.com/android/repository/platform-tools_r34.0.4-windows.zip)

Unzip it to a standalone folder and invoke `./fastboot` directly (without overwriting your system-wide `PATH` if you still need newer `adb` elsewhere):

```bash
./platform-tools/fastboot --version
# fastboot version 34.0.4-...

./platform-tools/fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img

```

For quick bring-up and repeated flashing on `merlinx`, keeping a copy of `r34.0.4` around is still the cleanest and most reliable option.
