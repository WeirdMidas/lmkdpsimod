# lmkd psi mod

**A module that optimizes background process management (lmkd, psi)**

## Overview

--- 

The module achieves efficient background process management by modifying memory management mechanisms (lmk, psi). And by improving background process management, the system can become smoother and more energy-efficient

This is an extension of the SkyScene-Addon focused on improving the behavior of lmkd. If you want an optimization that improves the kernel's memory management behavior, check out the [SkyScene Add-on](https://github.com/WeirdMidas/SkySceneAddon), it specifically handles this aspect, such as swapping, reclaim, and others

It was intended to be a fork of [LMKD-PSI-Activator](https://github.com/lululoid/LMKD-PSI-Activator) that optimizes the lmkd part more efficiently and better for Android multitasking. However, it became an original project due to the enormous difference in philosophy and optimization aspects

---

## Requirement

- Android 10 or higher
- Have PSI enabled in the kernel (Required)
- Have ZRAM enabled in your kernel (Required)
- Any Root Manager

## Installation

- Install the module, restart your device, and have fun
- Other LMKs are not compatible

## FAQ

### Sources

- [Official Documentation about lmkd provided by Google](https://source-android-com.translate.goog/docs/core/perf/lmkd?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc)

### Suggestions for Complementary Modules

- [NoSwipeToKill](https://github.com/dantmnf/NoSwipeToKill): lsposed module by [dantmnf](https://github.com/dantmnf) to reduce the aggressiveness of HyperOS/MIUI in killing processes, recommended for users of Xiaomi ROMs that use lsposed

## Credit

@lululoid    