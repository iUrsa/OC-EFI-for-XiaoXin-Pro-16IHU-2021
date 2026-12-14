# Lenovo XiaoXin Pro 16IHU 2021 - OpenCore EFI
[中文简体](README.md) | **English**

An OpenCore bootloader configuration for the Lenovo XiaoXin Pro 16IHU 2021 (model 82L9，**intel i5-11300H**), an Intel 11th-Generation Tiger Lake laptop. It is a machine-specific build: Iris Xe graphics is driven by WhateverXe instead of WhateverGreen, the Synaptics I2C touchpad uses the full VoodooI2C stack, the Intel cAVS/SST digital microphone uses TGLDmic, and the Realtek ALC257 codec uses AppleALC.

## Contents

1. [Overview](#1)
2. [Hardware Information](#2)
3. [EFI Directory Structure](#3)
4. [Driver (Kext) Inventory](#4)
5. [ACPI Modifications ](#5)
6. [Implementation Notes](#6)
7. [How to Use This EFI](#7)
8. [Regenerating the Three Codes (Serial / MLB / UUID)](#8)
9. [Cautions](#9)
10. [List of EFI files](#10)
11. [Acknowledgments](#11)
## 1. Overview

| Item | Value |
| --- | --- |
| Bootloader | [OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg)(OpenCanopy GUI picker) |
| Target machine | Lenovo XiaoXin Pro 16IHU 2021, model 82L9 |
| Platform | Intel Tiger Lake-H, 11th Generation |
| CPU / iGPU | Core i5-11300H / Iris Xe (device 9A49) |
| SMBIOS | MacBookPro16,2 |
| Kexts | 24 enabled out of 24 declared |

## 2. Hardware Information

| Component | Details | Relevance to macOS |
| --- | --- | --- |
| Laptop model | Lenovo XiaoXin Pro 16IHU 2021, model 82L9, board LNVNB161216, BIOS GRCN30WW (2024-03-29) | SMBIOS spoofed to MacBookPro16,2 |
| CPU | 11th Gen Intel Core i5-11300H @ 3.10 GHz, Tiger Lake-H, 4C/8T, 8 MB L3 | SSDT-PLUG + CPUID spoof 0x000906EA for power management |
| Memory | 16 GB (2 x 8 GB) Samsung DDR4-3200, M471A1G44AB0-CWE | Reported natively; CustomMemory off |
| iGPU | Intel Iris Xe Graphics, Tiger Lake GT2, 8086:9A49 rev 01 | Driven by WhateverXe + DVMT framebuffer patch |
| dGPU | NVIDIA GeForce MX450, 10DE:1F97, 2 GB | Not used under macOS; no NVIDIA drivers |
| Audio codec | Realtek ALC257, 10EC:0257, via Intel SST | AppleALC; boot-arg alcid=18 |
| Digital microphone | Intel cAVS/SST PDM Digital Mic controller, 8086:A0C8 | TGLDmic kext |
| Wi-Fi / Bluetooth | Intel Wi-Fi 6 AX201 160 MHz (CNVi) | AirportItlwm + IntelBluetoothFirmware + BlueToolFixup |
| Touchpad | Synaptics I2C HID, 06CB:CD3E, PNP0C50 | VoodooI2C / VoodooI2CHID, polling mode |
| Storage | **SK hynix PC711 512 GB NVMe HFS512GDE9X084N** | PC711Probe for MSI-X compatibility |

## 3. EFI Directory Structure

```
EFI/
├── BOOT/
│   └── BOOTx64.EFI
└── OC/
    ├── config.plist
    ├── OpenCore.efi
    ├── ACPI/        SSDT-PLUG, SSDT-EC-USBX-LAPTOP, SSDT-AWAC, SSDT-PNLF, SSDT-XOSI (.aml)
    ├── Drivers/     OpenRuntime.efi, OpenCanopy.efi, OpenHfsPlus.efi, ResetNvramEntry.efi
    ├── Kexts/       all kernel extensions listed in section 4
    ├── Tools/       OpenShell.efi (disabled in config)
    └── Resources/   OpenCanopy themes, audio and fonts
```


## 4. Kext Inventory

### 4.1 Core, SMC and power management

| Kext | Version | Status | Notes |
| --- | --- | --- | --- |
| Lilu.kext | 1.7.3 | ON | Patching foundation, must load first |
| VirtualSMC.kext | 1.3.9 | ON | SMC emulation required for macOS |
| SMCBatteryManager.kext | 1.3.9 | ON | Battery status (ships SSDT-BATC.dsl) |
| SMCProcessor.kext | 1.3.9 | ON | CPU sensors / temperature |
| SMCSuperIO.kext | 1.3.9 | ON | Super I/O / fan sensors |
| PC711Probe.kext | 1.8.1 | ON | SK hynix PC711 NVMe MSI-X fix; MinKernel 20.0-MaxKernel 24.99 |

### 4.2 Graphics - Intel Iris Xe

| Kext | Version | Status | Notes |
| --- | --- | --- | --- |
| WhateverXe.kext  | 0.8.6 | ON | Driver for Iris Xe 9A49; never combine with WhateverGreen |
| AMFIAnchor.kext | 0.1.2 | ON | AMFI code-signing trust for WhateverXe; MaxKernel 25.99 |
| AMFIAnchorInjector.kext | 1.0.0 | ON | Codeless official anchor injector; MaxKernel 25.99 |

Implementation notes: the framebuffer is configured through DeviceProperties on PciRoot(0x0)/Pci(0x2,0x0) with framebuffer-patch-enable=1 and framebuffer-stolenmem=0x03C00000 (60 MB), paired with -igfxdvmt and -disablegfxfirmware. Backlight is provided by SSDT-PNLF on _SB.PC00.GFX0 with UID 0x13. This is a software-only iGPU path; the MX450 dGPU is unused. Relevant boot-args: -allow3d, -wex-edp-rate-auto, -wex-cdclk-sanitize.

### 4.3 Touchpad / input 

| Kext | Version | Status | Notes |
| --- | --- | --- | --- |
| VoodooI2C.kext  | 2.9.1 | ON | I2C bus driver with Tiger Lake PCH controller 8086:A0E8 added |
| - VoodooGPIO.kext | 1.1 | ON | GPIO plug-in |
| - VoodooI2CServices.kext | 1.0 | ON | Support plug-in |
| - **VoodooI2CHID.kext** | 1.0 | ON | HID-over-I2C for Synaptics 06CB:CD3E / PNP0C50, **polling mode** |
| VoodooInput.kext | 1.1.6 | ON | Shared multi-touch layer for VoodooI2CHID gestures |
| VoodooPS2Controller.kext | 2.3.7 | ON | PS/2 controller, including power key |
| - VoodooPS2Keyboard.kext | 2.3.7 | ON | PS/2 keyboard plug-in |

Implementation notes: the Synaptics touchpad sits on the Tiger Lake I2C bus and appears as PNP0C50. macOS only exposes I2C resources when it reports as Windows 2012 or newer, so SSDT-XOSI is paired with the _OSI to XOSI DSDT rename. The stack is forced into polling mode for stability via -vi2c-force-polling.

### 4.4 Audio and microphone 

| Kext | Version | Status | Notes |
| --- | --- | --- | --- |
| AppleALC.kext | 1.9.9 | ON | Realtek ALC257; comment says layout 11 but active boot-arg alcid=18 overrides it |
| TGLDmic.kext | 0.5.0 | ON | Intel cAVS/SST PDM digital microphone on 8086:A0C8; enabled with -tgldmic |

Implementation notes: this laptop uses an Intel SST-connected digital microphone rather than an analog HDA pin, so AppleALC alone cannot enable it. TGLDmic binds directly to the 0xA0C8 PCI audio controller. Supported IDs: A0C8, 9DC8, A348, 06C8, 02C8, 43C8, 34C8. Speakers/headphones and the PDM mic are handled by two different drivers. The layout mismatch between the kext comment and the active alcid boot-arg should be cleaned up.

### 4.5 Network and connectivity

| Kext | Version | Status | Notes |
| --- | --- | --- | --- |
| AirportItlwm.kext | 2.4.0 | ON | Intel AX201 Wi-Fi with native macOS Wi-Fi UI |
| IntelBluetoothFirmware.kext | 2.4.0 | ON | Loads firmware for Intel Bluetooth |
| BlueToolFixup.kext | 2.7.5 | ON | Bluetooth stack patch for Intel, macOS 12+, MinKernel 21.0 |
| HoRNDIS.kext | 9.2 | ON | Android USB Tethering (RNDIS) Support |

### 4.6 USB mapping

| Kext | Version | Status |Notes |
| --- | --- | --- | --- |
| USBToolBox.kext | 1.2.0 | ON | USB port map injection engine |
| UTBDefault.kext | 1.0 | ON | Generic installer map only; replace with a machine-specific UTBMap |

### 4.7 UEFI drivers

All enabled: OpenRuntime.efi (required), OpenCanopy.efi (GUI picker), OpenHfsPlus.efi (HFS+), ResetNvramEntry.efi (NVRAM reset). OpenShell.efi is present under Tools but disabled. OpenCore audio (AudioSupport) is off; sound is handled inside macOS.

## 5. ACPI Modifications 

### 5.1 Injected SSDTs (all enabled)

| SSDT | Purpose |
| --- | --- |
| SSDT-PLUG.aml | Sets plugin-type=1 on CPU0/PR00 for native Intel CPU power management |
| SSDT-EC-USBX-LAPTOP.aml | Creates a fake EC (EC__) and adds USBX power properties for laptop USB |
| SSDT-AWAC.aml | Fixes the AWAC/RTC conflict so macOS can use the real-time clock |
| SSDT-PNLF.aml | Adds the PNLF backlight device to _SB.PC00.GFX0 with UID 0x13 for Iris Xe brightness |
| SSDT-XOSI.aml | Defines XOSI returning Windows 2012+ so I2C devices (TPD0) expose resources under macOS |

### 5.2 DSDT renames (ACPI / Patch, enabled, target DSDT)

| Rename | Find to Replace | Why |
| --- | --- | --- |
| HDAS to HDEF | 48444153 to 48444546 | Renames the Tiger Lake audio controller to the name AppleALC expects, enabling ALC257 audio |
| _OSI to XOSI | 5F4F5349 to 584F5349 | Redirects all _OSI queries to SSDT-XOSI, releasing the I2C resources the Synaptics touchpad needs |

### 5.3 Kernel patch

Remove non-monotonic time panic: patches thread_invoke and thread_dispatch in the kernel. Identifier kernel, Count 2, MinKernel 21.0.0, MaxKernel 24.99.99 (macOS 12-15). Suppresses a spurious panic caused by non-monotonic timestamps.

### 5.4 Key OpenCore settings

Kernel quirks on: AppleCpuPmCfgLock, AppleXcpmCfgLock, AppleXcpmExtraMsrs, DisableIoMapper, DisableLinkeditJettison, DisableRtcChecksum, PanicNoKextDump, PowerTimeoutKernelPanic. Booter quirks on: AvoidRuntimeDefrag, EnableSafeModeSlide, EnableWriteUnprotector, ProvideCustomSlide, SetupVirtualMap, SyncRuntimePermissions. FuzzyMatch on, SecureBootModel Disabled, Vault Optional, SIP csr-active-config=0x0803, CPUID spoof 0x000906EA.

Boot-args: ~~keepsyms=1 debug=0x100~~ -allow3d -disablegfxfirmware -igfxdvmt -vi2c-force-polling alcid=18 -wex-edp-rate-auto -wex-cdclk-sanitize -tgldmic

## 6. Implementation Notes


| Item | Status | Notes |
| --- | --- | --- |
| iGPU / Xe graphics | Implemented | WhateverXe + AMFIAnchor + DVMT patch + PNLF backlight; do not add WhateverGreen |
| Touchpad | Implemented | Full VoodooI2C stack with TGL I2C device and XOSI workaround, polling mode |
| Speakers / headphones | Test layout | AppleALC active layout 18, comment still says 11; confirm and align |
| Digital microphone | Implemented | TGLDmic bound to A0C8 with -tgldmic; verify input in macOS |
| Wi-Fi / Bluetooth | Implemented | - |
| NVMe | Implemented | PC711Probe for the SK hynix drive; note the MaxKernel 24.99 cap |
| USB ports | Temporary | Generic UTBDefault map in use; a custom UTBMap is still needed |
| Kernel panics | Mitigated | Non-monotonic-time patch plus IntelBTPatcher disabled; debug flags retained |


## 7. How to Use / Reuse This EFI

- Direct copy only on identical hardware. This EFI is tuned to the i5-11300H / Iris Xe 9A49 / ALC257 / AX201 / Synaptics 06CB:CD3E / PC711 combination.
- Regenerate ACPI for a different machine. All five SSDTs depend on Tiger Lake paths (_SB.PC00, GFX0, I2C controller). Rebuild them against the target DSDT with tools such as SSDTTime.
- Rebuild the USB map. Replace UTBDefault.kext with a UTBMap generated on the target machine using USBToolBox; the generic map will mis-map ports.
- Match the graphics driver to the GPU. WhateverXe is for Tiger Lake Iris Xe. Use the appropriate driver for other Intel GPUs and never stack WhateverXe with WhateverGreen.
- Re-test the audio layout. Try alternative alcid values, keep the one with working speakers, mic and headphone switching, then align the comment.
- Respect kernel-version caps. PC711Probe and the non-monotonic-time patch stop at MaxKernel 24.99 (macOS 15). Look for updated versions rather than simply raising the cap.
- Regenerate a unique SMBIOS identity. Produce a fresh serial, MLB, UUID and ROM for each machine.
- For Sequoia stability: Use ResetNvramEntry after major changes.
- Validate incrementally: change one thing at a time and keep the last working config as a backup.

## 8. Regenerating and Filling in the Three Codes (Serial / MLB / UUID)

The published EFI has had its three identifiers removed. Specifically, these fields under `PlatformInfo > Generic` in `OC/config.plist` (and in all backup configs) are set to empty strings: `SystemSerialNumber` (serial), `MLB` (mainboard serial) and `SystemUUID`. This is deliberate: a public EFI must never carry real or reused identifiers, which can cause duplicate-identifier problems with Apple services (iMessage, FaceTime, App Store). If you use this EFI on a similar machine, generate a fresh, matching set and fill it in as follows.

`PlatformInfo > Automatic` is `true` and `UpdateSMBIOS` is `true` with `UpdateSMBIOSMode = Create`, so OpenCore will generate a temporary set on first boot even with the fields empty. For a real machine you should still generate a proper set manually so the values are model-consistent and accepted by Apple services.


- Generate with [OCAT](https://github.com/ic005k/OCAuxiliaryTools)

It prints a serial number and a matching MLB on the same line. Keep them together: the serial and MLB must come from the same generated pair, otherwise iMessage/FaceTime activation will fail.
![eg.Screenshot](Images/OCAT-Screenshot.png)


## 9. Cautions

- Some kexts (WhateverXe, AMFIAnchor, TGLDmic) are community/beta builds; keep a known-good config before updating macOS.
- SIP is partially disabled (csr-active-config=0x0803) and SecureBootModel is off. This is common for Hackintoshes but reduces security.
- ~~The config retains sample #WARNING header keys and a commented prev-lang:kbd note; these are harmless leftovers but can be tidied up.~~
- Debug logging is verbose (high DisplayLevel, AppleDebug/ApplePanic on, keepsyms=1 debug=0x100). It helps diagnose problems but can slow boot; trim once stable.
- AppleALC handles the ALC257 codec while TGLDmic handles the Intel PDM mic; neither alone covers both.
- The NVIDIA MX450 has no macOS support here; display runs entirely on Iris Xe.
- Keep a bootable USB with the last working EFI and reset NVRAM after changing kexts or SMBIOS.

## 10. List of EFI files
|  |  |
| --- | --- |
| Core / SMC / Power Management | [Lilu.kext](https://github.com/acidanthera/Lilu) 、 [VirtualSMC.kext](https://github.com/acidanthera/VirtualSMC) ( SMCBatteryManager.kext、SMCProcessor.kext、SMCSuperIO.kext  )、 [PC711Probe.kext](https://github.com/hrx114514x/PC711Probe) |
| Graphics — Iris Xe | [WhateverXe.kext](https://github.com/b00t0x/WhateverXe) 、 [AMFIAnchor.kext](https://github.com/b00t0x/AMFIAnchor) 、 [AMFIAnchorInjector.kext](https://github.com/b00t0x/AMFIAnchor) |
| Touchpad / Input | [VoodooI2C.kext](https://github.com/alexandred/VoodooI2C) (VoodooGPIO.kext、VoodooI2CServices.kext、VoodooI2CHID.kext) [VoodooInput.kext](https://github.com/acidanthera/VoodooInput) 、[VoodooPS2Controller.kext](https://github.com/acidanthera/VoodooPS2) (VoodooPS2Keyboard.kext) |
| Audio / Microphone | [AppleALC.kext](https://github.com/acidanthera/AppleALC) 、 [TGLDmic.kext](https://github.com/vikenzo196/TGLDmic) |
| Network & Connectivity | [AirportItlwm.kext](https://github.com/OpenIntelWireless/itlwm) ｜ [IntelBluetoothFirmware.kext](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) ｜ [BlueToolFixup.kext](https://github.com/acidanthera/BrcmPatchRAM)<br>[HoRNDIS.kext](https://github.com/joshuawise/horndis) |
| USB Mapping | [USBToolBox.kext](https://github.com/USBToolBox/kext) ｜ [UTBDefault.kext](https://github.com/USBToolBox/kext) |
| UEFI Drivers | [OpenRuntime.efi](https://github.com/acidanthera/OpenCorePkg) ｜ [OpenCanopy.efi](https://github.com/acidanthera/OpenCorePkg) ｜ [OpenHfsPlus.efi](https://github.com/acidanthera/OpenCorePkg) ｜ [ResetNvramEntry.efi](https://github.com/acidanthera/OpenCorePkg)<br>[OpenShell.efi](https://github.com/acidanthera/OpenCorePkg) |




## 11. Acknowledgments
This EFI would not be possible without the work of many open-source projects and community contributors, to whom we extend our sincere gratitude. Thanks to the [Acidanthera](https://github.com/acidanthera) team — [OpenCore](https://github.com/acidanthera/OpenCorePkg), [Lilu](https://github.com/acidanthera/Lilu), [VirtualSMC](https://github.com/acidanthera/VirtualSMC), [AppleALC](https://github.com/acidanthera/AppleALC), [VoodooPS2](https://github.com/acidanthera/VoodooPS2) and [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) — which form the foundation of the entire Hackintosh ecosystem. Thanks to [b00t0x](https://github.com/b00t0x/WhateverXe) for WhateverXe and AMFIAnchor, bringing graphics acceleration to Tiger Lake Iris Xe under macOS; to [alexandred/VoodooI2C](https://github.com/alexandred/VoodooI2C), the [OpenIntelWireless](https://github.com/OpenIntelWireless/itlwm) Wi-Fi and Bluetooth stack, [USBToolBox](https://github.com/USBToolBox/kext), and the authors of [TGLDmic](https://github.com/vikenzo196/TGLDmic) and [PC711Probe](https://github.com/hrx114514x/PC711Probe), whose work enables the touchpad, wireless networking, USB mapping, digital microphone and NVMe on this machine. Gratitude also goes to the [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) and the wider community for their long-accumulated knowledge and documentation. This project is shared for technical reference and learning only; all credit belongs to the original authors and community.
