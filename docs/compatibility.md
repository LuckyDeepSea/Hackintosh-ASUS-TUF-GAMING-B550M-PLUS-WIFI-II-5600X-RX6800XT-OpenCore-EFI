# 兼容性说明

实测环境：macOS 26.7.3（Build `25G342`，Darwin 25.6.0），OpenCore 1.0.9 开发版。更换硬件、系统版本或驱动版本后，表现可能不同。

## 系统版本

macOS 26 Tahoe 是 Apple 最后一个支持 Intel（x86_64）的 macOS 版本；从 macOS 27（Golden Gate）开始仅支持 Apple Silicon。

本仓库的 EFI（AMD 内核补丁、RTLAirLink Wi‑Fi 驱动、SimpleHDA 等）只面向 macOS 26 的 x86_64 环境，不能用于 macOS 27 及以上。

## 硬件兼容性

| 硬件 | 状态 | 说明 |
| --- | --- | --- |
| Ryzen 5 5600X | 正常 | AMD_Vanilla（`beta` 分支）内核补丁 + `ProvideCurrentCpuInfo=true`；`RestrictEvents` 显示正确的 CPU 名称 |
| RX 6800 XT | 正常 | Navi 21 原生驱动，WhateverGreen + `agdpmod=pikera`；DisplayPort 输出与 DP 音频正常；随航不可用，见下文 |
| 有线网卡 RTL8125B | 正常 | `RTL812xLucy` 1.1.3 驱动，内建，`en0`；macOS 26 自带的 `AppleEthernetRL` 已屏蔽 |
| 无线网卡（板载 M.2 模块） | 正常 | Realtek RTL8852BE（`10ec:b852`，AzureWave 模块，PCIe 接口）；`RTLAirLink` 1.1.1 与配套的 IOSkywalkFamily / IO80211FamilyLegacy，Wi‑Fi 6 连接正常 |
| 蓝牙（同无线模块集成） | 正常 | Realtek 蓝牙（`13d3:3571`），与 Wi‑Fi 集成在同一块 M.2 模块上，经模块的 USB 2.0 接口呈现为 USB 设备；`BlueToolFixup` + `RealtekBluetoothFirmware`，配对、连接正常 |
| 声卡 ALCS1200A | 正常 | `AppleALC` 1.9.9 布局 31 + `SimpleHDA` 1.0.3，内建输出、输入、麦克风正常 |
| NVMe 系统盘（MAXIO MAP1602） | 正常 | 原生驱动；通过 `built-in` 标记为内建盘；`NVMeFix.kext` 禁用保留 |
| USB 端口 | 正常 | `USBMap.kext` 映射 `PTXH`（11 个端口）与 `XHC0`（8 个端口）；后置/前置 USB 3.x、后置 USB 2.0、板载蓝牙、AURA 灯、USB 音频与键鼠 HUB 工作正常；主板前置 USB 3.2 Gen1 扩展排针当前使用 1 个端口，前置 USB 2.0 排针当前经 USB 2.0 Hub 接入，详见 [usb-mapping.md](usb-mapping.md) |
| 显示器（双屏） | 正常 | 主屏 2560×1440 HiDPI @ 235 Hz；副屏（竖屏，旋转 270°）1440×2560 HiDPI @ 75 Hz；DisplayPort 输出，DP 音频正常 |

## Apple 生态功能（Wi‑Fi / 蓝牙）

使用板载 M.2 无线模块（Realtek RTL8852BE）提供的 Wi‑Fi 与同模块集成的蓝牙，不需要更换博通网卡。macOS 26.7.3 下实测：

- Wi‑Fi、蓝牙正常；
- 隔空投送（AirDrop）正常；
- 连续互通 / 接力（Handoff）正常；
- 通用剪贴板（Universal Clipboard）正常。

RTLAirLink 项目还说明支持即时热点、连续互通相机、iPhone 镜像、自动解锁等功能，这些没有逐一验证。驱动与蓝牙协议栈的配套要求见 [kexts-drivers.md](kexts-drivers.md)。

## 随航（Sidecar）不可用

随航（Sidecar，把 iPad 当作扩展屏/镜像屏）在这套硬件上无法正常连接。这是图形编码路径与 SMBIOS 机型导致的问题，与 RTLAirLink 的 Wi‑Fi/蓝牙无关（隔空投送、接力、通用剪贴板都正常）。

- `MacPro7,1`（2019 Mac Pro）真机带有 Apple T2 安全芯片，macOS 在 `MacPro7,1` 机型上执行随航时，预期由 T2 承担 HEVC 硬件编码/桥接编码（BridgeEncode）。
- 这台机器没有 T2，Ryzen 5 5600X 也没有核显，不存在 Intel Quick Sync 编码路径；系统仍按 `MacPro7,1` 的要求寻找 T2/编码硬件，因此随航连接失败（iPad 停在“正在连接”或黑屏）。
- 这并不完全是因为 RX 6800 XT 不支持 H.265 编码：Navi 21 本身具备 HEVC 编解码能力，但 `MacPro7,1` 机型下 macOS 的随航路径依赖 T2，不直接使用独显编码；只有换到预期使用核显/Quick Sync 的机型并强制使用 AMD 编码器，社区里才有成功报告。

### 尝试恢复随航（未实测）

可参考 Acidanthera 的 [FeatureUnlock](https://github.com/acidanthera/FeatureUnlock)（Lilu 插件，可在不受支持的机型上解锁随航、AirPlay 到 Mac、通用控制、连续互通相机、NightShift 等）。其 README 对随航的说明：

- 可靠使用随航需要活跃的 Intel 核显，大多数只有独立显卡的机器都会遇到问题；
- AMD 独显机器如果使用 `iMac19,x` 或 `iMac20,x` 的 SMBIOS，并执行：
  ```bash
  defaults write com.apple.AppleGVA gvaForceAMDKE -boolean yes
  ```
  可能可以工作。

社区（[AMD-OSX/bugtracker #1](https://github.com/AMD-OSX/bugtracker/issues/1)）里的尝试思路是：把 SMBIOS 从 `MacPro7,1` 改为 `iMac19,1` 或 `iMac20,1/20,2`，安装 `FeatureUnlock.kext`，再执行上面的 `gvaForceAMDKE` 命令。反馈显示这样可以连上随航，但没有核显时实际编码会回退到 AVC 或低码率 HEVC，画质很差；有人通过调整码率缓解：

```bash
defaults write com.apple.sidecar.display MinBitrate -int 250000000
defaults write com.apple.sidecar.display MaxBitrate -int 250000000
```

注意：

- 该方案未实测；尝试前建议备份 EFI 与当前 SMBIOS。
- 改为 `iMac19,x` / `iMac20,x` 会改变整机 SMBIOS，需要重新生成三码，并可能影响电源管理、DRM/硬件解码、睡眠等功能；iMac 机型预期存在 Intel 核显，AMD 无核显平台并不被推荐。
- `FeatureUnlock` 在 macOS 26 上无需额外参数即可加载；其 README 提到在 macOS 26 以上系统需要 `-carbeta`（或 `-lilubetaall`）。
