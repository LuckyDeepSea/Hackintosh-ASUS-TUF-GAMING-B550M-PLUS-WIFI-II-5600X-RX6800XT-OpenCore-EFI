# ASUS TUF GAMING B550M-PLUS WIFI II · Ryzen 5 5600X · RX 6800 XT 黑苹果 OpenCore EFI

本仓库是一套针对下列硬件整理的 OpenCore 黑苹果 EFI 配置，对应 macOS Tahoe 26（macOS 26.7.3，Build `25G342`，Darwin 25.6.0），SMBIOS 为 `MacPro7,1`。

## 硬件环境

| 部件 | 型号 | 说明 |
| --- | --- | --- |
| CPU | AMD Ryzen 5 5600X | 6 核 12 线程，Zen 3 |
| 主板 | ASUS TUF GAMING B550M-PLUS WIFI II | B550，BIOS 需按下方设置 |
| 显卡 | AMD Radeon RX 6800 XT | Navi 21（`0x73bf`），16 GB，DisplayPort 输出 |
| 内存 | 64 GB DDR4 | — |
| 系统盘 | NVMe SSD，MAXIO MAP1602 控制器（`1e4b:1602`） | 通过 `built-in` 标记为内建盘 |
| 有线网卡 | Realtek RTL8125B 2.5GbE | `RTL812xLucy` 驱动，`en0` |
| 无线网卡 / 蓝牙 | 板载 M.2 无线模块（AzureWave，Realtek RTL8852BE） | Wi‑Fi 6（`10ec:b852`，PCIe）由 `RTLAirLink` 驱动，仅限 macOS 26；蓝牙（`13d3:3571`）集成在同一 M.2 模块上，在系统中通过 USB 2.0 接口呈现，由 `BlueToolFixup` + `RealtekBluetoothFirmware` 驱动 |
| 声卡 | Realtek ALCS1200A（`0x10EC0B00`） | 布局 31，`AppleALC` + `SimpleHDA` |
| 显示器 | 双显示器（DisplayPort） | 主屏 2560×1440 HiDPI @ 235 Hz；副屏竖屏 1440×2560 HiDPI @ 75 Hz；支持 DP 音频 |

软件版本：

- OpenCore：1.0.9 开发版（master，2026-12-18 构建）；官方 GitHub Releases 最新正式版为 1.0.8（2026-09-27）
- `AppleALC` 1.9.9、`RTLAirLink` / `RTLAirBridge` / `RTLAirLinkFront` 1.1.1、`SimpleHDA` 1.0.3，其余组件见 [docs/kexts-drivers.md](docs/kexts-drivers.md)

## 适用范围

本仓库是基于上述硬件与 macOS 26.7.3 整理的 OpenCore 配置，仅在这套环境上验证过。同型号或相近硬件可以参考；其它硬件或 macOS 版本请按实际情况调整后使用。

macOS 26 Tahoe 是 Apple 最后一个支持 Intel（x86_64）的 macOS 版本，从 macOS 27（Golden Gate）开始仅支持 Apple Silicon；本仓库仅按 macOS 26 配置和验证。

## 兼容性概览

在 macOS 26.7.3 下：

- 有线网卡 RTL8125B、无线网卡 RTL8852BE 与蓝牙均正常；隔空投送（AirDrop）、连续互通/接力（Handoff）、通用剪贴板（Universal Clipboard）等 Apple 生态功能可用。
- 声卡 ALCS1200A（布局 31）、RX 6800 XT（含 DP 音频）、NVMe 系统盘工作正常；USB 端口映射由 `USBMap.kext` 负责，`PTXH` 11 个、`XHC0` 8 个端口按逐口插拔结果配置，板载蓝牙、AURA 灯、USB 音频与键鼠 HUB 正常工作，见 [docs/usb-mapping.md](docs/usb-mapping.md)。
- **随航（Sidecar）不可用**：`MacPro7,1` 机型在真机上依靠 Apple T2 芯片/核显完成随航所需的 HEVC 编码，这台机器没有 T2，CPU 也没有核显（RX 6800 XT 为独显），因此无法连接。恢复思路（Acidanthera/FeatureUnlock、改用 iMac SMBIOS 等）未实测，详见 [docs/compatibility.md](docs/compatibility.md)。

## SMBIOS（三码）说明

已把 `config.plist` 中本机的 SMBIOS 三码（`SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM`）脱敏。

使用这份 EFI 前，请用自己的机器重新生成整套 SMBIOS，不要直接沿用仓库里的值：

1. 使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)（或同类工具）生成 `MacPro7,1` 的序列号、Board Serial、SmUUID；
2. 将结果分别填入 `SystemSerialNumber`、`MLB`、`SystemUUID`；
3. `ROM` 填 6 字节（通常取目标机器有线网卡的 MAC 地址，例如 `en0` 的 MAC）；
4. `SystemProductName` 保持 `MacPro7,1`，`Automatic` 保持 `true`；
5. 改完后建议在 OpenCore 菜单执行一次 Reset NVRAM，并重新检查 iMessage / FaceTime 等服务。

## 目录结构

```text
.
├── README.md
├── .gitignore
├── docs
│   ├── compatibility.md        # 硬件兼容性与随航说明
│   ├── opencore-config.md      # config.plist 逐项说明
│   ├── kexts-drivers.md        # 驱动与 kext 清单、作用与加载顺序
│   ├── usb-mapping.md          # USB 端口定制（USBMap.kext）说明
│   ├── theme-resources.md      # 主题、图标与 Resources 说明
│   └── maintenance.md          # 更新方法、注意事项与验证清单
└── EFI
    ├── BOOT
    │   ├── BOOTx64.efi
    │   ├── .contentFlavour
    │   └── .contentVisibility
    └── OC
        ├── OpenCore.efi
        ├── config.plist
        ├── .contentFlavour
        ├── .contentVisibility
        ├── ACPI/               # SSDT-CPUR / SSDT-EC-USBX-DESKTOP / SSDT-SBUS-MCHC
        ├── Drivers/            # HfsPlus / OpenCanopy / OpenRuntime / ResetNvramEntry / ToggleSipEntry
        ├── Kexts/              # 20 个 kext（NVMeFix 禁用保留）
        └── Resources/          # 音频、字体、标签、三套 OpenCanopy 图标主题
```

## 文档

| 文档 | 内容 |
| --- | --- |
| [docs/compatibility.md](docs/compatibility.md) | 硬件兼容性、Apple 生态功能实测、随航（Sidecar）不可用的原因与尝试方案 |
| [docs/opencore-config.md](docs/opencore-config.md) | `config.plist` 各分区配置、内核补丁、NVRAM、boot-args、SMBIOS 注入方式等 |
| [docs/kexts-drivers.md](docs/kexts-drivers.md) | kext 与 UEFI 驱动清单、版本、用途、加载顺序及音频/Wi‑Fi/蓝牙/网卡方案 |
| [docs/usb-mapping.md](docs/usb-mapping.md) | USB 端口定制：`USBMap.kext` 原理、PTXH/XHC0 端口表、核对结果与重新生成方法 |
| [docs/theme-resources.md](docs/theme-resources.md) | OpenCanopy 主题与 Resources 目录、背景色/缩放/图标集切换、元数据文件说明 |
| [docs/maintenance.md](docs/maintenance.md) | OpenCore、AMD_Vanilla、kext、主题资源的更新方式，已知取舍与重启验证清单 |

## BIOS 设置

下面是凭记忆记录的 BIOS 设置，参考了华硕 B550 系列 BIOS 手册和官方 FAQ；不同 BIOS 版本的菜单名称、位置和可选值可能略有差异，**不能保证 100% 准确，请以你机器 BIOS 里实际看到的为准，找不到的项跳过即可**（开机按 `Del` 或 `F2` 进 BIOS，`F7` 切 Advanced Mode）。

- `Boot → Boot Configuration → Fast Boot`：`Disabled`
- `Boot → CSM (Compatibility Support Module) → Launch CSM`：`Disabled`
- `Boot → Secure Boot → OS Type`：`Other OS`（选 `Windows UEFI Mode` 会开启安全启动）
- `Advanced → PCI Subsystem Settings`
  - `Above 4G Decoding`：`Enabled`
  - `Re-Size BAR Support`：`Auto`（部分版本为 `Enabled`/`Disabled`，选 `Enabled`）；需先关闭 `Launch CSM` 才能开启。不开 ReBAR 也能使用，配置里的 `ResizeAppleGpuBars=0` 对两种情况都兼容
- `Advanced → SATA Configuration → SATA Mode`：`AHCI`
- `Advanced → Onboard Devices Configuration`
  - `HD Audio Controller`：`Enabled`
  - `Serial Port Configuration → Serial Port`：`Off`
- `Advanced → USB Configuration`
  - `XHCI Hand-off`：`Enabled`
  - `Legacy USB Support`：`Enabled` 或 `Auto`
- `Advanced → AMD CBS → IOMMU`：保持默认即可；本配置已启用 `DisableIoMapper=true`，开或关都不需要特意改（部分 BIOS 版本可能在 `NBIO Common Options` 子菜单下）

改完按 `F10` 保存退出。USB 端口映射由 `USBMap.kext` 负责（见 [docs/usb-mapping.md](docs/usb-mapping.md)），不要额外开启 `XhciPortLimit`。

## 使用方法

1. 按上文生成并替换自己的 SMBIOS 三码；核对 `config.plist` 是否符合你的硬件（尤其是网卡、声卡、无线网卡不同的时候）。
2. 挂载 EFI 分区并备份原有 EFI：
   ```bash
   diskutil list
   sudo diskutil mount diskXsY
   ```
3. 将本仓库的 `EFI` 目录复制到 EFI 分区根目录，保持目录结构不变。拷贝到 FAT32 分区时注意以点开头的文件不要被工具改名（见 [docs/theme-resources.md](docs/theme-resources.md) 中关于 `.contentVisibility` 的说明）。
4. 开机从 `OpenCore` 启动。配置已启用 `LauncherOption=Full`，首次启动后会把 `OpenCore` 写入 UEFI 最高优先级启动项。
5. 引导菜单默认为黑底 GoldenGate 主题；`HideAuxiliary=true`，macOS Recovery、Time Machine、Reset NVRAM、Toggle SIP 等辅助项需要按 **空格键** 展开。鼠标可直接操作菜单。
6. 双系统说明：配置为 `UpdateSMBIOSMode=Custom` + `CustomSMBIOSGuid=true`，所以 macOS 看到 `MacPro7,1`，Windows 仍看到主板真实的 SMBIOS（CPU、主板等硬件信息正常）。Windows 下依赖 Apple SMBIOS 的工具（如 Boot Camp）不可用，这是该方案的预期行为。
7. 硬件不同的情况：换用其它 NVMe（如三星等）时可考虑启用已保留但禁用的 `NVMeFix.kext`；不同声卡需要调整 `alcid` / `AppleALC` 布局；不同网卡/无线网卡需要替换对应驱动。

## 来源与参考

- [Acidanthera OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) / [OcBinaryData](https://github.com/acidanthera/OcBinaryData) / [Dortania build-repo](https://github.com/dortania/build-repo)（OpenCore 开发版构建）
- [Acidanthera Lilu](https://github.com/acidanthera/Lilu)、[VirtualSMC](https://github.com/acidanthera/VirtualSMC)、[WhateverGreen](https://github.com/acidanthera/WhateverGreen)、[AppleALC](https://github.com/acidanthera/AppleALC)、[RestrictEvents](https://github.com/acidanthera/RestrictEvents)、[NVMeFix](https://github.com/acidanthera/NVMeFix)、[BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM)、[FeatureUnlock](https://github.com/acidanthera/FeatureUnlock)
- [AMD-OSX/AMD_Vanilla](https://github.com/AMD-OSX/AMD_Vanilla)（`beta` 分支）
- [xnpty/RTLAirLink](https://github.com/xnpty/RTLAirLink)
- [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA)
- [Mieze/RTL812xLucy](https://github.com/Mieze/RTL812xLucy)
- [trulyspinach/SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor)（含 `AMDRyzenCPUPowerManagement`）、[aluveitie/RadeonSensor](https://github.com/aluveitie/RadeonSensor)、[ChefKissInc/SMCRadeonSensors](https://github.com/ChefKissInc/SMCRadeonSensors)
- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)、[Dortania OpenCore Post-Install Guide](https://dortania.github.io/OpenCore-Post-Install/)、[Dortania Getting Started With ACPI](https://github.com/dortania/Getting-Started-With-ACPI)
- [CorpNewt SSDTTime](https://github.com/corpnewt/SSDTTime)、[USBToolBox](https://github.com/USBToolBox/tool)、[CorpNewt USBMap](https://github.com/corpnewt/USBMap)
- 其它组件：`AMFIPass`、`IOSkywalkFamily`、`IO80211FamilyLegacy`、`BlueToolFixup`、`RealtekBluetoothFirmware` 由 RTLAirLink 发布包提供；`AppleMCEReporterDisabler`（XLNC）
- [ASUS PRIME/PRO/ProArt/TUF GAMING B550/A520 系列 BIOS 手册](https://dlcdnets.asus.com/pub/ASUS/misc/Manual/PRIME_TUF_GAMING_B550_Series_BIOS_EM_WEB_EN.pdf)、[ASUS FAQ：如何开启 Resize BAR](https://www.asus.com.cn/support/FAQ/1046107)
