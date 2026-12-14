# 联想 小新 Pro 16IHU 2021 - OpenCore EFI
**中文简体** | [English](README_EN.md)

面向联想小新Pro 16IHU 2021（型号 82L9，**intel i5-11300H**）的 OpenCore 引导配置。这是一套针对具体机型的配置：Iris Xe 核显使用 WhateverXe 而非 WhateverGreen，Synaptics I2C 触控板使用完整 VoodooI2C 驱动栈，Intel cAVS/SST 数字麦克风使用 TGLDmic，Realtek ALC257 声卡使用 AppleALC。

## 目录

1. [简介](#1)
2. [本机硬件信息](#2)
3. [EFI 目录结构](#3)
4. [驱动（Kext）列表](#4)
5. [ACPI 修改项（重点）](#5)
6. [实施情况备注](#6)
7. [套用建议](#7)
8. [重新生成三码](#8)
9. [注意事项](#9)
10. [资源列表](#10)
11. [致谢](#11)


## 1. 简介

| 项目 | 内容 |
| --- | --- |
| 引导程序 | [OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg)（OpenCanopy 图形选择器） |
| 目标机型 | 联想 小新 Pro 16IHU 2021，型号 82L9 |
| 平台 | Intel Tiger Lake-H，第十一代 |
| CPU / 核显 | Core i5-11300H / Iris Xe（设备 9A49） |
| SMBIOS | MacBookPro16,2 |
| 驱动 | 24 项中启用 24 项 |

## 2. 本机硬件信息

| 部件 | 详细信息 | 与 macOS 的关联 |
|---| --- | --- |
| 笔记本型号 | 联想 小新 Pro 16IHU 2021，型号 82L9<br> 主板 LNVNB161216<br> BIOS GRCN30WW（2024-03-29）/GRCN26WW | SMBIOS 冒充为 MacBookPro16,2 |
| 处理器 | 11 代 Intel Core i5-11300H @ 3.10 GHz，Tiger Lake-H，4 核 8 线程，8 MB 三级缓存 | SSDT-PLUG + CPUID 伪装 0x000906EA 实现电源管理 |
| 内存 | 16 GB（2 x 8 GB）三星 DDR4-3200，M471A1G44AB0-CWE | 原生识别；CustomMemory 关闭 |
| 核显 | Intel Iris Xe Graphics，Tiger Lake GT2，8086:9A49 rev 01 | 由 WhateverXe + DVMT 帧缓冲补丁驱动 |
| 独显 | NVIDIA GeForce MX450，10DE:1F97，2 GB | macOS 下不使用；无 NVIDIA 驱动 |
| 声卡编解码器 | 瑞昱 ALC257，10EC:0257，走 Intel SST 总线 | AppleALC；启动参数 alcid=18 |
| 数字麦克风 | Intel cAVS/SST PDM 数字麦克风控制器，8086:A0C8 | TGLDmic 驱动 |
| 无线网卡 / 蓝牙 | Intel Wi-Fi 6 AX201 160 MHz（CNVi） | AirportItlwm + IntelBluetoothFirmware + BlueToolFixup |
| 触控板 | Synaptics I2C HID，06CB:CD3E，PNP0C50 | VoodooI2C / VoodooI2CHID，轮询模式 |
| 存储 | **SK hynix PC711 512 GB NVMe HFS512GDE9X084N** | PC711Probe 解决 MSI-X 兼容性 |


## 3. EFI 目录结构

```
EFI/
├── BOOT/
│   └── BOOTx64.EFI
└── OC/
    ├── config.plist
    ├── OpenCore.efi
    ├── ACPI/        SSDT-PLUG、SSDT-EC-USBX-LAPTOP、SSDT-AWAC、SSDT-PNLF、SSDT-XOSI (.aml)
    ├── Drivers/     OpenRuntime.efi、OpenCanopy.efi、OpenHfsPlus.efi、ResetNvramEntry.efi
    ├── Kexts/       第 4 节列出的全部内核扩展
    ├── Tools/       OpenShell.efi（配置中已禁用）
    └── Resources/   OpenCanopy 主题、音频与字体
```


## 4. 驱动（Kext）列表

### 4.1 核心、SMC 与电源管理

| 驱动 | 版本 | 状态 |  备注 |
| --- | --- | --- | --- |
| Lilu.kext | 1.7.3 | 启用 | 众多驱动依赖的补丁基础，必须最先加载 |
| VirtualSMC.kext | 1.3.9 | 启用 | macOS 启动必需的 SMC 模拟 |
| SMCBatteryManager.kext | 1.3.9 | 启用 | 电池状态（附带 SSDT-BATC.dsl） |
| SMCProcessor.kext | 1.3.9 | 启用 | CPU 传感器 / 温度 |
| SMCSuperIO.kext | 1.3.9 | 启用 | Super I/O / 风扇传感器 |
| PC711Probe.kext | 1.8.1 | 启用 | SK hynix PC711 NVMe 的 MSI-X 修复；MinKernel 20.0-MaxKernel 24.99 |

### 4.2 显卡 - Intel Iris Xe

| 驱动 | 版本 | 状态 | 备注 |
| --- | --- | --- | --- |
| WhateverXe.kext  | 0.8.6 | 启用 | 面向 Iris Xe 9A49；绝不可与 WhateverGreen 混用 |
| AMFIAnchor.kext | 0.1.2 | 启用 | 为 WhateverXe 建立 AMFI 代码签名信任；MaxKernel 25.99 |
| AMFIAnchorInjector.kext | 1.0.0 | 启用 | 官方无执行文件的 anchor 注入器；MaxKernel 25.99 |

实施要点：帧缓冲通过 PciRoot(0x0)/Pci(0x2,0x0) 上的 DeviceProperties 配置，framebuffer-patch-enable=1、framebuffer-stolenmem=0x03C00000（60 MB），配合 -igfxdvmt 与 -disablegfxfirmware。背光由 SSDT-PNLF 在 _SB.PC00.GFX0（UID 0x13）上提供。这是纯核显软驱方案，MX450 独显未启用。相关启动参数：-allow3d、-wex-edp-rate-auto、-wex-cdclk-sanitize。

### 4.3 触控板 / 输入

| 驱动 | 版本 | 状态 | 备注 |
| --- | --- | --- | --- |
| VoodooI2C.kext  | 2.9.1 | 启用 | I2C 总线驱动，已加入 Tiger Lake PCH 控制器 8086:A0E8 |
| - VoodooGPIO.kext | 1.1 | 启用 | GPIO 插件 |
| - VoodooI2CServices.kext | 1.0 | 启用 | 支撑插件 |
| - **VoodooI2CHID.kext** | 1.0 | 启用 | 面向 Synaptics 06CB:CD3E / PNP0C50 的 HID-over-I2C，**轮询模式** |
| VoodooInput.kext | 1.1.6 | 启用 | 为 VoodooI2CHID 手势提供共享多点触控层 |
| VoodooPS2Controller.kext | 2.3.7 | 启用 | PS/2 控制器，含电源键 |
| - VoodooPS2Keyboard.kext | 2.3.7 | 启用 | PS/2 键盘插件 |

实施要点：Synaptics 触控板挂在 Tiger Lake 的 I2C 总线上，在 macOS 中呈现为 PNP0C50。macOS 只有在报告为 Windows 2012 或更新时才暴露 I2C 资源，因此 SSDT-XOSI 与 _OSI 改名为 XOSI 的 DSDT 改名配套使用。整套栈由 -vi2c-force-polling 强制进入轮询模式以保证稳定。

### 4.4 声卡与麦克风 

| 驱动 | 版本 | 状态 |  备注 |
| --- | --- | --- | --- |
| AppleALC.kext | 1.9.9 | 启用 | 瑞昱 ALC257；注释写 layout 11，但实际启动参数 alcid=18 会覆盖它 |
| TGLDmic.kext| 0.5.0 | 启用 | Intel cAVS/SST PDM 数字麦克风，位于 8086:A0C8；由 -tgldmic 启用 |

实施要点：本机使用 Intel SST 连接的数字麦克风，而非模拟 HDA 引脚，所以单靠 AppleALC 无法启用它。TGLDmic 直接绑定到 0xA0C8 PCI 音频控制器。支持的 ID：A0C8、9DC8、A348、06C8、02C8、43C8、34C8。扬声器/耳机与 PDM 麦克风由两个不同驱动分别处理。kext 注释与实际 alcid 参数的 layout 不一致，建议整理。

### 4.5 网络与连接

| 驱动 | 版本 | 状态 |  备注 |
| --- | --- | --- | --- |
| AirportItlwm.kext | 2.4.0 | 启用 | Intel AX201 Wi-Fi，原生 macOS Wi-Fi 界面 |
| IntelBluetoothFirmware.kext | 2.4.0 | 启用 | 加载 Intel 蓝牙固件 |
| BlueToolFixup.kext | 2.7.5 | 启用 | Intel 蓝牙栈补丁，macOS 12+，MinKernel 21.0 |
| HoRNDIS.kext | 9.2 | 启用 | 安卓手机 USB 网络共享（RNDIS）支持 |

### 4.6 USB 映射

| 驱动 | 版本 | 状态 | 作用 / 备注 |
| --- | --- | --- | --- |
| USBToolBox.kext | 1.2.0 | 启用 | USB 端口映射注入引擎 |
| UTBDefault.kext | 1.0 | 启用 | 仅为通用安装映射；应替换为本机专用 UTBMap |

### 4.7 UEFI 驱动

全部启用：OpenRuntime.efi（必需）、OpenCanopy.efi（图形选择器）、OpenHfsPlus.efi（HFS+）、ResetNvramEntry.efi（NVRAM 重置）。OpenShell.efi 位于 Tools 但已禁用。OpenCore 音频（AudioSupport）关闭，声音由 macOS 内部处理。

## 5. ACPI 修改项 

### 5.1 注入的 SSDT（全部启用）

| SSDT | 作用 |
| --- | --- |
| SSDT-PLUG.aml | 在 CPU0/PR00 上设置 plugin-type=1，启用原生 Intel CPU 电源管理 |
| SSDT-EC-USBX-LAPTOP.aml | 创建虚拟 EC（EC__），并为笔记本 USB 添加 USBX 供电属性 |
| SSDT-AWAC.aml | 修复 AWAC/RTC 冲突，让 macOS 使用实时时钟 |
| SSDT-PNLF.aml | 在 _SB.PC00.GFX0（UID 0x13）添加 PNLF 背光设备，用于 Iris Xe 亮度调节 |
| SSDT-XOSI.aml | 定义 XOSI 返回 Windows 2012+，使 I2C 设备（TPD0）在 macOS 下暴露资源 |

### 5.2 DSDT 改名（ACPI / Patch，启用，目标 DSDT）

| 改名 | 修改内容 | 原因 |
| --- | --- | --- |
| HDAS 改为 HDEF | 48444153 改为 48444546 | 把 Tiger Lake 音频控制器改名为 AppleALC 期望的名称，使 ALC257 音频工作 |
| _OSI 改为 XOSI | 5F4F5349 改为 584F5349 | 把所有 _OSI 查询重定向到 SSDT-XOSI，释放 Synaptics 触控板所需的 I2C 资源 |

### 5.3 内核补丁

移除非单调时间崩溃（Remove non-monotonic time panic）：给内核的 thread_invoke 与 thread_dispatch 打补丁。标识符 kernel，Count 2，MinKernel 21.0.0，MaxKernel 24.99.99（macOS 12-15）。抑制因时间戳非单调触发的误报内核崩溃。

### 5.4 关键 OpenCore 设置

Kernel quirks 开启：AppleCpuPmCfgLock、AppleXcpmCfgLock、AppleXcpmExtraMsrs、DisableIoMapper、DisableLinkeditJettison、DisableRtcChecksum、PanicNoKextDump、PowerTimeoutKernelPanic。Booter quirks 开启：AvoidRuntimeDefrag、EnableSafeModeSlide、EnableWriteUnprotector、ProvideCustomSlide、SetupVirtualMap、SyncRuntimePermissions。FuzzyMatch 开，SecureBootModel Disabled，Vault Optional，SIP csr-active-config=0x0803，CPUID 伪装 0x000906EA。

启动参数：~~keepsyms=1 debug=0x100~~（可删除） -allow3d -disablegfxfirmware -igfxdvmt -vi2c-force-polling alcid=18 -wex-edp-rate-auto -wex-cdclk-sanitize -tgldmic

## 6. 实施情况


| 项目 | 状态 | 说明 |
| --- | --- | --- |
| 核显 / Xe 显卡 | 已实施 | WhateverXe + AMFIAnchor + DVMT 补丁 + PNLF 背光；不要添加 WhateverGreen |
| 触控板 | 已实施 | 完整 VoodooI2C 栈，含 TGL I2C 设备与 XOSI 变通，轮询模式 |
| 扬声器 / 耳机 | 测试布局 | AppleALC 当前 layout 18，注释仍写 11；请确认并统一 |
| 数字麦克风 | 已实施 | TGLDmic 绑定 A0C8，由 -tgldmic 启用；请在 macOS 中验证输入 |
| Wi-Fi / 蓝牙 | 已实施 | WiFi、蓝牙、隔空随Mac OS版本更新，可能不适配，请自行切换驱动或补丁 |
| NVMe | 已实施 | PC711Probe 适配 SK hynix 硬盘；注意 MaxKernel 24.99 上限 |
| USB 端口 | 通用方案 | 目前使用通用 UTBDefault 映射，仍需本机专用 UTBMap |
| 内核崩溃 | 已缓解 | 非单调时间补丁；保留调试参数 |


## 7. 套用建议

- 仅同型号硬件可直接照搬。本 EFI 针对 i5-11300H / Iris Xe 9A49 / ALC257 / AX201 / Synaptics 06CB:CD3E / PC711 组合调校。
- 换机器务必重做 ACPI。五个 SSDT 都依赖 Tiger Lake 路径（_SB.PC00、GFX0、I2C 控制器），请针对目标 DSDT 用 SSDTTime 等工具重新生成。
- 重建 USB 映射。用 USBToolBox 在目标机器上生成 UTBMap 替换 UTBDefault.kext，通用映射会导致端口错位。
- 显卡驱动要与 GPU 匹配。WhateverXe 仅用于 Tiger Lake Iris Xe；其他 Intel GPU 请用对应驱动，且绝不要把 WhateverXe 与 WhateverGreen 叠加。
- 重新测试声卡 layout。尝试不同 alcid 值，选出扬声器、麦克风、耳机切换都正常的那个，并同步修正注释。
- 留意内核版本上限。PC711Probe 与非单调时间补丁在 MaxKernel 24.99（macOS 15）处停止，应寻找更新版本而非简单抬高上限。
- 重新生成唯一的 SMBIOS 身份。为每台机器生成新的序列号、MLB、UUID、ROM。
- Sequoia 稳定性：重大改动后使用 ResetNvramEntry。
- 增量验证：一次只改一处，并保留最后可用的配置作为备份。

## 8. 重新生成并填入三码（序列号 / MLB / UUID）

本次发布的 EFI 已删除三码。具体而言，`OC/config.plist`（以及所有备份配置）中 `PlatformInfo > Generic` 下的三个字段已清空为空字符串：`SystemSerialNumber`（序列号）、`MLB`（主板序列号）、`SystemUUID`。这是有意为之：公开 EFI 绝不能携带真实或复用的标识符，否则会导致 Apple 服务（iMessage、FaceTime、App Store）出现重复标识问题。如果你在类似机型上使用这份 EFI，请生成一套全新的、相互匹配的三码并按下面的方法填入。

`PlatformInfo > Automatic` 为 `true`，`UpdateSMBIOS` 为 `true` 且 `UpdateSMBIOSMode = Create`，因此即使字段为空，OpenCore 首次启动时也会生成一套临时值。但在真机上仍建议手动生成一套规范的值，以保证与机型匹配并被 Apple 服务接受。

### 方法一：用 [OCAT](https://github.com/ic005k/OCAuxiliaryTools) 生成（推荐）


它会输出一个序列号和与之匹配的 MLB。请成对使用：序列号与 MLB 必须来自同一次生成，否则 iMessage/FaceTime 激活会失败。
![三码生成](Images/OCAT-Screenshot.png)



## 9. 注意事项

- 部分驱动（WhateverXe、AMFIAnchor、TGLDmic）属于社区/测试版本，升级 macOS 前请保留一份已知可用的配置。
- SIP 被部分关闭（csr-active-config=0x0803）且 SecureBootModel 关闭；这是黑苹果常见做法，但会降低安全性。
- 调试日志较详细（DisplayLevel 高、AppleDebug/ApplePanic 开启、keepsyms=1 debug=0x100），有助于排查但会拖慢启动，稳定后可精简。
- AppleALC 负责 ALC257 编解码，TGLDmic 负责 Intel PDM 麦克风，任一个都无法单独覆盖两者。
- NVIDIA MX450 在此没有 macOS 支持，显示完全依赖 Iris Xe。
- 始终保留一份装有最后可用 EFI 的可启动 U 盘，并在更换 kext 或 SMBIOS 后重置 NVRAM。

## 10. 资源列表

|  |  |
| --- | --- |
| 核心 / SMC / 电源管理 | [Lilu.kext](https://github.com/acidanthera/Lilu) 、 [VirtualSMC.kext](https://github.com/acidanthera/VirtualSMC) ( SMCBatteryManager.kext、SMCProcessor.kext、SMCSuperIO.kext  )、 [PC711Probe.kext](https://github.com/hrx114514x/PC711Probe) |
| 显卡 — Iris Xe | [WhateverXe.kext](https://github.com/b00t0x/WhateverXe) 、 [AMFIAnchor.kext](https://github.com/b00t0x/AMFIAnchor) 、 [AMFIAnchorInjector.kext](https://github.com/b00t0x/AMFIAnchor) |
| 触控板 / 输入 | [VoodooI2C.kext](https://github.com/alexandred/VoodooI2C) (VoodooGPIO.kext、VoodooI2CServices.kext、VoodooI2CHID.kext) [VoodooInput.kext](https://github.com/acidanthera/VoodooInput) 、[VoodooPS2Controller.kext](https://github.com/acidanthera/VoodooPS2) (VoodooPS2Keyboard.kext)
| 声卡 / 麦克风 | [AppleALC.kext](https://github.com/acidanthera/AppleALC) 、 [TGLDmic.kext](https://github.com/vikenzo196/TGLDmic) |
| 网络与连接 | [AirportItlwm.kext](https://github.com/OpenIntelWireless/itlwm) ｜ [IntelBluetoothFirmware.kext](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) ｜ [BlueToolFixup.kext](https://github.com/acidanthera/BrcmPatchRAM)<br>[HoRNDIS.kext](https://github.com/joshuawise/horndis) |
| USB 映射 | [USBToolBox.kext](https://github.com/USBToolBox/kext) ｜ [UTBDefault.kext](https://github.com/USBToolBox/kext) |
| UEFI 驱动 | [OpenRuntime.efi](https://github.com/acidanthera/OpenCorePkg) ｜ [OpenCanopy.efi](https://github.com/acidanthera/OpenCorePkg) ｜ [OpenHfsPlus.efi](https://github.com/acidanthera/OpenCorePkg) ｜ [ResetNvramEntry.efi](https://github.com/acidanthera/OpenCorePkg)<br>[OpenShell.efi](https://github.com/acidanthera/OpenCorePkg) |



## 11. 致谢

本 EFI 的实现离不开众多开源项目与社区贡献者的成果，在此谨致以诚挚感谢。感谢 [Acidanthera](https://github.com/acidanthera) 团队——[OpenCore](https://github.com/acidanthera/OpenCorePkg)、[Lilu](https://github.com/acidanthera/Lilu)、[VirtualSMC](https://github.com/acidanthera/VirtualSMC)、[AppleALC](https://github.com/acidanthera/AppleALC)、[VoodooPS2](https://github.com/acidanthera/VoodooPS2) 与 [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) 构成了整个黑苹果生态的基石。感谢 [b00t0x](https://github.com/b00t0x/WhateverXe) 的 WhateverXe 与 AMFIAnchor，使 Tiger Lake Iris Xe 核显在 macOS 上获得图形加速；感谢 [alexandred/VoodooI2C](https://github.com/alexandred/VoodooI2C)、[OpenIntelWireless](https://github.com/OpenIntelWireless/itlwm) 的 Wi-Fi 与蓝牙驱动栈、[USBToolBox](https://github.com/USBToolBox/kext)，以及 [TGLDmic](https://github.com/vikenzo196/TGLDmic)、[PC711Probe](https://github.com/hrx114514x/PC711Probe) 等项目作者，让触控板、无线网络、USB 映射、数字麦克风与 NVMe 在本机型上正常工作。同时感谢 [Dortania 安装指南](https://dortania.github.io/OpenCore-Install-Guide/)及整个社区长期积累的经验与文档。本项目仅作技术分享与学习参考，所有功劳归于上述原作者与社区。
