---
title: "android_kernel_xiaomi_mt6768_S"
status: "completed"
tags: ["android", "kernel", "mali", "mali-g52", "mt6768", "droidspace"]
repo: "https://github.com/Dracen-W/android_kernel_xiaomi_mt6768_S"
summary: "Android 4.19 kernel on Android 17 for Redmi Note 9 (merlinx, MT6768) with backported features for DroidSpace support and updated Mali DDK from r32p1 to r49p1, remaining backwards-compatible with older stock GPU drivers."
order: 2
subprojects:
  - name: "r49p1 GPU Driver Upgrade (vendor S)"
    repo: "https://github.com/Dracen-W/r49p1_GPUDriverUpgrade_for_redmi_merlinx_mt6768_vendorS"
    summary: "Android vendor S Mali r49p1 userspace driver upgrade package for Redmi Note 9; relies on the updated Mali DDK in this kernel."
    status: "completed"
---