# lmkd psi mod

**A module that optimizes the management of background processes through lmkd**

## Overview

The module achieves efficient background process management by modifying memory management mechanisms (lmk, psi). And by improving background process management, the system can become smoother and more energy-efficient

This is an extension of the SkyScene-Addon focused on improving the behavior of lmkd. If you want an optimization that improves the kernel's memory management behavior, check out the [SkyScene Add-on](https://github.com/WeirdMidas/SkySceneAddon), it specifically handles this aspect, such as swapping, reclaim, and others

It was intended to be a fork of [LMKD-PSI-Activator](https://github.com/lululoid/LMKD-PSI-Activator) that optimizes the lmkd part more efficiently and better for Android multitasking. However, it became an original project due to the enormous difference in philosophy and optimization aspects

## Requirement

- Android 10 or higher
- Have PSI enabled in the kernel
- Have ZRAM enabled in the kernel
- 3GB or more of RAM (Optional)

## Installation

- Install the module, restart your device, and have fun
- Other LMKs are not compatible, only lmkd is compatible

## FAQ

### Sources

- [Official Documentation about lmkd (Low Memory Killer Daemon)](https://source-android-com.translate.goog/docs/core/perf/lmkd?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc) provided by Google

### Suggestions for Complementary Modules

- [NoSwipeToKill](https://github.com/dantmnf/NoSwipeToKill): lsposed module by [dantmnf](https://github.com/dantmnf) to reduce the aggressiveness of HyperOS/MIUI in killing processes, recommended for users of Xiaomi ROMs that use lsposed
- [A1Memory](https://github.com/OneB1ank/A1Memory): A memory management module that implements an OEM-style memory management framework in the system server, allowing you to control certain parts of memory management more efficiently than modern Android. Exclusive to Android 8-14

## Credit

@Doug Hoyte  
@topjohnwu  
@卖火炬的小菇凉--改进在红米K20pro上的zram兼容性  
@钉宫--模块配置文件放到更容易找到的位置  
@予你长情i--发现与蝰蛇杜比音效共存版magisk模块冲突导致panel读写错误  
@choksta --协助诊断v4版FSCC固定过多文件到内存  
@yishisanren --协助诊断v5版FSCC在三星平台固定过多文件到内存  
@方块白菜 --协助调试在联发科X10平台ZRAM相关功能  
@Simple9 --协助诊断在Magisk低于19.0的不兼容问题  
@〇MH1031 --协助诊断位于/system/bin二进制工具集的不兼容问题  
@yc9559 -- The creator of qti-mem-opt     
@unintellectual-hypothesis -- Some functions and ideas     
@Iamlooper -- For the magisk MMT Reborn template      