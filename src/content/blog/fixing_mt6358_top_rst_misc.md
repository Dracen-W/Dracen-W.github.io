---
title: "Fixing MT6358 TOP_RST_MISC Bit Definitions in Linux and U-Boot"
description: "Why hardware long-press reset fails on MT6358 PMIC devices like Redmi Note 9 (merlinx) in mainline Linux and U-Boot, and how fixing the TOP_RST_MISC bitmasks resolves it."
publishDate: 2026-12-13
tags: ["discoveries", "linux", "u-boot", "merlinx", "troubleshooting"]
language: "English"
---

While bringing up **U-Boot** and **mainline Linux** on the **Redmi Note 9 (`merlinx`, MT6768 + MT6358 PMIC)**, I noticed that the hardware long-press reset key (holding the power button to force-reboot) did not work at all.

## Root Cause

Tracing the PMIC key driver revealed that mainline Linux (`drivers/input/keyboard/mtk-pmic-keys.c`, introduced in commit `994673dc6657`)—as well as the downstream MT6768 U-Boot tree (`drivers/button/button-mtk-pmic.c`), which ported the same definitions—defines `mt6358_regs` by reusing the older **MT6397** bit positions for the `MT6358_TOP_RST_MISC` (`0x14c`) register.

On actual MT6358 hardware, those fields sit at completely different bit offsets:

| Register Field | Mainline Definition (MT6397) | MT6358 Actual Hardware | Impact |
| :--- | :---: | :---: | :--- |
| `RG_HOMEKEY_RST_EN` | `BIT(5)` | `BIT(8)` | Writes to the wrong bit; cannot enable/disable Home (Volume) key reset |
| `RG_PWRKEY_RST_EN` | `BIT(6)` | `BIT(9)` | Writes to the wrong bit; cannot enable Power key reset |
| `RG_PWRKEY_RST_TD` | `GENMASK(9, 8)` | `GENMASK(13, 12)` | Overlaps the real reset-enable bits (`BIT(8)` and `BIT(9)`) |

### Why It Silently Broke on Every Boot

The worst part is the overlap in `RG_PWRKEY_RST_TD`. When the driver initializes the long-press timeout with the default value `0` (8 seconds) using `GENMASK(9, 8)`, it **writes `0` directly into `BIT(8)` and `BIT(9)`**—which on MT6358 are the actual `RG_HOMEKEY_RST_EN` and `RG_PWRKEY_RST_EN` bits.

As a result, the driver actively cleared the hardware reset enable bits on every boot, disabling hardware long-press force-reboot even when `mediatek,long-press-mode` was enabled.

## The Fix

Define and use dedicated MT6358 bitmasks in `mt6358_regs`:

```c
#define MTK_PMIC_MT6358_RST_DU_MASK	GENMASK(13, 12)
#define MTK_PMIC_MT6358_PWRKEY_RST	BIT(9)
#define MTK_PMIC_MT6358_HOMEKEY_RST	BIT(8)
```

In addition, on `merlinx`, `&mt6358keys` in the Device Tree (`mt6768-xiaomi-merlin.dts`) needs `mediatek,long-press-mode` explicitly set; otherwise `mtk-pmic-keys` / `button-mtk-pmic` defaults to `LP_DISABLE` (`0`):

```dts
&mt6358keys {
	mediatek,long-press-mode = <1>;
	power-off-time-sec = <0>;
};
```

This enables single Power-key hardware long-press reset (mode `1`) with the standard 8-second timeout (`0`).

## Current Status & Commits

- **Linux driver (mainline)**: Verified on real MT6768 + MT6358 hardware. After sending [an initial patch](https://lore.kernel.org/all/20261213133433.19460-1-dracen1111@gmail.com/), I learned that Ilia Snezhkov had already submitted [the same MT6358 fix](https://lore.kernel.org/linux-input/20261126000706.15649-2-iasnezhkov@gmail.com/) earlier (without mainline hardware verification), so I dropped the duplicate and added my [Tested-by](https://www.google.com/search?q=https%3A%2F%2Flore.kernel.org%2Flinux-input%2F20261213140651.20702-1-dracen1111%40gmail.com%2F) to that thread · [fork commit](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FDracen-W%2Fmt6768-mainline-linux%2Fcommit%2F01c69d5a5cddf309603587b3389f87fced9a58b0)
- **Linux DTS (`mt6768-mainline/linux`)**: Verified across cold reboots on `merlinx` and submitted via [mt6768-mainline/linux#2](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fmt6768-mainline%2Flinux%2Fpull%2F2) (maintainer plans to pull the driver fix and pick the DT patch) · [commit](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FDracen-W%2Fmt6768-mainline-linux%2Fcommit%2F95fb6d367dedc0540b9467253a81f4cebe1c7835)
- **MT6768 U-Boot (`mt6768-mainline/u-boot`)**: **Merged** via [mt6768-mainline/u-boot#1](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fmt6768-mainline%2Fu-boot%2Fpull%2F1) · [driver fix](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FDracen-W%2Fu-boot-MT6768%2Fcommit%2Fb67ce34279c128736aa41cba303ccf69160b6bd6) · [merlin DTS](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FDracen-W%2Fu-boot-MT6768%2Fcommit%2F96fa3d1d625e2e3bf70dffd6fb4897e709b978f8)
