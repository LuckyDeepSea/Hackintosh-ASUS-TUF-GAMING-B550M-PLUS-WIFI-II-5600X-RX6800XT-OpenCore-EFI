# 驱动与 kext 清单

## UEFI 驱动（`EFI/OC/Drivers`）

`config.plist` 的 `UEFI → Drivers` 启用全部 5 个驱动，均为 `LoadEarly=false`、无启动参数：

| 驱动 | 来源 | 日期 | 用途 |
| --- | --- | --- | --- |
| `HfsPlus.efi` | Apple 原版 HFS+ 驱动（OcBinaryData） | 2023-01-04 | 读取 HFS+ 卷（安装盘、恢复盘等） |
| `OpenCanopy.efi` | Acidanthera OpenCorePkg | 2026-12-25 | OpenCanopy 图形引导界面 |
| `OpenRuntime.efi` | Acidanthera OpenCorePkg | 2026-12-25 | OpenCore 运行时服务，必需 |
| `ResetNvramEntry.efi` | Acidanthera OpenCorePkg | 2026-12-25 | 在引导菜单添加 Reset NVRAM 系统项 |
| `ToggleSipEntry.efi` | Acidanthera OpenCorePkg | 2026-12-25 | 在引导菜单添加 Toggle SIP 项，切换 SIP |

`OpenCanopy`、`OpenRuntime`、`ResetNvramEntry`、`ToggleSipEntry` 与 `OpenCore.efi`、`BOOTx64.efi` 为同一批 2026-12-25 的 1.0.9-dev 构建（与 Dortania nightly `OpenCorePkg-e1340b5` 逐文件 SHA-256 一致）。更新 OpenCore 时这几个文件要一起替换为同版本。

关于 `HfsPlus.efi` 与 `OpenHfsPlus.efi`：

- `HfsPlus.efi`：Apple 原版 HFS+ 驱动，来自 [OcBinaryData](https://github.com/acidanthera/OcBinaryData)（OpenCorePkg 因许可原因不包含）。OpenCore 官方文档列为 **Recommended（推荐）**；最后一次变更为 2023-01-04 的 `Fix W^X for firmware drivers for ExFat and HFS+`，当前文件 37,892 字节，SHA-256 `a55b5fff36578864ba6792c4c6369c71f6f35b61dd5a853ddf8583cd36c31d8f`。
- `OpenHfsPlus.efi`：OpenCorePkg 自带的开源重实现，40,960 字节。官方文档评价功能完整，但**速度约慢 3 倍，且未经过安全审计**；Dortania 指南同样推荐 `HfsPlus.efi`。
- 本配置只加载 `HfsPlus.efi`；HFS 驱动择一使用，不要同时加载多个（`OpenHfsPlus.efi`、`HfsPlusLegacy.efi`、`HfsPlus32.efi` 等）。

引导菜单默认 `HideAuxiliary=true`，Reset NVRAM、Toggle SIP 属于辅助项，需要按空格键才显示。

## kext（`EFI/OC/Kexts`）

`EFI/OC/Kexts` 下有 20 个顶层 kext，`Kernel → Add` 共 21 条，其中 20 条启用（19 个顶层 kext 加 `RTLAirLinkFront` 插件），`NVMeFix.kext` 禁用保留。

### 清单

| kext | 版本 | 状态 | Min / Max Kernel | 作用 |
| --- | --- | --- | --- | --- |
| `Lilu.kext` | 1.7.3 | 启用 | — | 内核补丁框架，多数 kext 的依赖 |
| `NVMeFix.kext` | 1.1.4 | 禁用 | — | 非 Apple NVMe 电源管理与超时修复；当前 MAP1602 硬盘不需要，保留备用 |
| `RTLAirBridge.kext` | 1.1.1 | 启用 | 25.0.0 / 25.99.99 | RTLAirLink 桥接：对 `bluetoothd`、`wifip2pd` 做进程私有 COW 页修补，提供蓝牙 Continuity 与 D2D 保护 |
| `IOSkywalkFamily.kext` | 1.0 | 启用 | 23.0.0 / — | RTLAirLink 配套的 Skywalk 协议栈 |
| `IO80211FamilyLegacy.kext` | 1200.12.2b1 | 启用 | 23.0.0 / — | RTLAirLink 配套的 IO80211 协议栈 |
| `AMFIPass.kext` | 1.4.1 | 启用 | — | 在保持 AMFI 的情况下放行所需组件，配合 `-amfipassbeta` |
| `RTLAirLink.kext` | 1.1.1 | 启用 | 25.0.0 / 25.99.99 | Realtek RTL8852BE 原生 Wi‑Fi 驱动（Wi‑Fi 6、AWDL/AirDrop、Continuity） |
| `RTLAirLinkFront.kext` | 1.1.1 | 启用 | 25.0.0 / 25.99.99 | 位于 `RTLAirLink.kext/Contents/PlugIns`，与 Bridge 通过 UUID 绑定 |
| `BlueToolFixup.kext` | 2.7.3 | 启用 | 21.0.0 / — | macOS 12+ 第三方蓝牙的用户态修补 |
| `RealtekBluetoothFirmware.kext` | 1.0.2 | 启用 | — | Realtek 蓝牙固件加载；板载 M.2 无线模块集成的蓝牙（`13d3:3571`，经 USB 2.0 接口） |
| `VirtualSMC.kext` | 1.3.9 | 启用 | — | SMC 模拟，传感器类插件的依赖 |
| `WhateverGreen.kext` | 1.7.2 | 启用 | — | 显卡修补，配合 `agdpmod=pikera`，处理 DP/HDMI 音频等 |
| `AMDRyzenCPUPowerManagement.kext` | 0.7.2 | 启用 | — | Ryzen 电源管理与 CPU 监控 |
| `SMCAMDProcessor.kext` | 1.0.1 | 启用 | — | 暴露 AMD CPU 温度、频率等传感器（依赖 VirtualSMC 与 AMDRyzenCPUPowerManagement） |
| `SMCRadeonSensors.kext` | 2.4.0 | 启用 | — | Radeon GPU 温度、功耗传感器（依赖 VirtualSMC） |
| `AppleALC.kext` | 1.9.9 | 启用 | — | 声卡布局补丁；官方版包含 `ALCS1200A` 的布局 31 |
| `SimpleHDA.kext` | 1.0.3 | 启用 | 25.0.0 / — | 在 macOS Tahoe 上恢复原生 AppleHDA，供 AppleALC 使用 |
| `AppleMCEReporterDisabler.kext` | 1.2 | 启用 | — | 在 AMD 平台禁用 AppleIntelMCEReporter |
| `RTL812xLucy.kext` | 1.1.3 | 启用 | — | Realtek RTL8125B 2.5GbE 有线网卡驱动（`en0`） |
| `RestrictEvents.kext` | 1.1.7 | 启用 | — | 配合 NVRAM `revpatch=sbvmm,cpuname`：检测 OTA 更新并显示正确 CPU 名称；默认 `revblock=auto` 拦截 PCI/内存通知 |
| `USBMap.kext` | 1.0 | 启用 | 19.0.0 / — | USB 端口映射（PTXH、XHC0） |

> 部分组件版本高于 GitHub Releases 页面的最新正式版（例如 AppleALC 1.9.9 / 正式版 1.9.8、Lilu 1.7.3 / 正式版 1.7.2、VirtualSMC 1.3.9 / 正式版 1.3.8、WhateverGreen 1.7.2 / 正式版 1.7.1、RestrictEvents 1.1.7 / 正式版 1.1.6、NVMeFix 1.1.4 / 正式版 1.1.3、BlueToolFixup 2.7.3 / 正式版 2.7.2），属于官方 nightly/构建仓库或 RTLAirLink 发布包配套的版本。更新时保持同一来源即可。

### 加载顺序

顺序与 `Kernel → Add` 一致，不能随意调整（括号内为 Min/MaxKernel）：

1. `Lilu.kext`
2. `NVMeFix.kext`（禁用）
3. `RTLAirBridge.kext`（25.0.0 – 25.99.99）
4. `IOSkywalkFamily.kext`（23.0.0+）
5. `IO80211FamilyLegacy.kext`（23.0.0+）
6. `AMFIPass.kext`
7. `RTLAirLink.kext`（25.0.0 – 25.99.99）
8. `RTLAirLink.kext/Contents/PlugIns/RTLAirLinkFront.kext`（25.0.0 – 25.99.99）
9. `BlueToolFixup.kext`（21.0.0+）
10. `RealtekBluetoothFirmware.kext`
11. `VirtualSMC.kext`
12. `WhateverGreen.kext`
13. `AMDRyzenCPUPowerManagement.kext`
14. `SMCAMDProcessor.kext`
15. `SMCRadeonSensors.kext`
16. `AppleALC.kext`
17. `SimpleHDA.kext`（25.0.0+）
18. `AppleMCEReporterDisabler.kext`
19. `RTL812xLucy.kext`
20. `RestrictEvents.kext`
21. `USBMap.kext`（19.0.0+）

RTLAirLink 相关条目必须保持上述相对顺序；`RTLAirLink`、`RTLAirBridge`、`RTLAirLinkFront` 需要同一版本。

## 各子系统说明

### 无线与蓝牙（RTLAirLink 方案）

- 硬件：主板板载 M.2 无线模块（AzureWave，Realtek RTL8852BE），Wi‑Fi 通过 PCIe 接口（`10ec:b852`），蓝牙集成在同一模块上，通过模块的 USB 2.0 接口呈现（`13d3:3571`），不是独立 USB 蓝牙适配器。无线与蓝牙分别由 RTLAirLink 和 BlueToolFixup + RealtekBluetoothFirmware 驱动。
- RTLAirLink 只支持 macOS Tahoe 26（Darwin 25.x），相关 kext 的 `MinKernel=25.0.0`、`MaxKernel=25.99.99`。
- 需要同时满足：
  - `Misc → Security → SecureBootModel=Disabled`
  - `boot-args` 包含 `-amfipassbeta`、`-btlfxallowanyaddr`
  - NVRAM 中 `bluetoothExternalDongleFailed=00`、`bluetoothInternalControllerInfo` 为全 0
  - `Kernel → Block` 屏蔽 `com.apple.iokit.IOSkywalkFamily`（23.0.0+）与 `com.apple.driver.AppleEthernetRL`（25.0.0+）
- 不要同时加载 `BroadTek.kext`，它会与 `RTLAirBridge.kext` 的 `bluetoothd` 补丁冲突；当前未安装。
- 隔空投送、连续互通/接力、通用剪贴板等 Apple 生态功能实测正常；随航（Sidecar）不可用，原因与尝试方案见 [compatibility.md](compatibility.md)。
- 当前版本 1.1.1（2026-12-18）：`RTLAirBridge` 在进程私有 COW 页修补 `bluetoothd`、`wifip2pd`，不修改共享 APFS 页，避免 APFS 哈希不匹配与 `bluetoothd` SIGBUS 崩溃循环；同时包含单次 `STATUS 621` 超时恢复和 `0BDA:B86A` 蓝牙支持。
- RTLAirLink 发布包附带的 Lilu 1.7.3 与当前使用的 Lilu 1.7.3 是不同构建（版本号相同），均可正常使用；升级 RTLAirLink 时无需替换现有 Lilu 等依赖（对应官方安装器的 `--keep-existing-deps` 行为）。

### 声卡（AppleALC + SimpleHDA）

- 声卡为 Realtek ALCS1200A（`0x10EC0B00`），使用布局 31（`alcid=31`）。`AppleALC.kext` 1.9.9 的 `HDAConfigDefault` 中包含 `Custom ALCS1200A Asus B550M Plus by ycg31` 布局 31（136 字节 ConfigData，WakeConfigData `01470c0201b70c02`），无需额外定制 kext。
- macOS Tahoe 移除了原生 AppleHDA，`SimpleHDA.kext` 1.0.3 负责恢复原生 AppleHDA，外置的 `AppleALC.kext` 负责布局补丁。两者同时启用时，SimpleHDA 会跳过内置 ALC 配置，交给外置 AppleALC 工作。
- 依赖：`Lilu ≥ 1.7.1`（当前 1.7.3）、`Kernel/Quirks/DisableLinkeditJettison=true`、`MinKernel=25.0.0`。
- SimpleHDA 1.0.3 内置 AppleALC 配置与 VoodooHDA 通用后端（`-shdavd`），并支持 `shdaid=X`（优先级高于 `alcid`）；当前使用外置 AppleALC 与布局 31，未使用通用后端。
- `SimpleHDA` 也支持单独使用（只保留 Lilu + SimpleHDA，移除外置 AppleALC 后使用内置配置）。

### 有线网卡（RTL812xLucy）

- `RTL812xLucy.kext` 1.1.3 驱动 RTL8125B（`en0`）。macOS 26 自带的 `AppleEthernetRL` 会被屏蔽，避免与 RTL812xLucy 冲突。
- 支持 AppleVTD，但本配置使用 `DisableIoMapper=true`（禁用 AppleVTD），驱动可正常工作。

### 显卡与传感器

- RX 6800 XT 原生支持，使用 `WhateverGreen.kext` + `boot-args` 的 `agdpmod=pikera`。不需要 `device-id` 伪造，也不注入 `CFG,CFG_USE_AGDC`。
- **CPU 监控**：`AMDRyzenCPUPowerManagement.kext` + `SMCAMDProcessor.kext` 配合 **AMD Power Gadget** 查看 CPU 频率、温度、功耗等。`AMDRyzenCPUPowerManagement` 提供 Ryzen 电源管理与数据采集，`SMCAMDProcessor` 是 VirtualSMC 插件，把传感器数据发布给 AMD Power Gadget 以及 iStat 等 SMC 监控工具；AMD Power Gadget 从 [trulyspinach/SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor/releases) 下载，不在本仓库内。两者必须按当前顺序加载。
- **GPU 监控**：`SMCRadeonSensors.kext` 是 VirtualSMC 插件，向 SMC 导出 Radeon 显卡温度等传感器数据，配合 **RadeonSensor** 的状态栏应用（RadeonGadget）使用；应用来自 [aluveitie/RadeonSensor](https://github.com/aluveitie/RadeonSensor)，不在本仓库内，需要另行下载。

### USB 端口映射

- `USBMap.kext` 1.0 为无二进制 kext（`AppleUSBHostMergeProperties`），通过 `pcidebug` 匹配 `PTXH`（`1022:43ee`）与 `XHC0`（`1022:149c`），注入带 `usb-port-number` / `usb-port-type` 和 `kUSBMuxEnabled=true` 的端口表；`config.plist` 中保持 `Kernel → Quirks → XhciPortLimit=false`。
- 端口清单、`UsbConnector` 类型、核对结果与重新生成方法见 [usb-mapping.md](usb-mapping.md)。
