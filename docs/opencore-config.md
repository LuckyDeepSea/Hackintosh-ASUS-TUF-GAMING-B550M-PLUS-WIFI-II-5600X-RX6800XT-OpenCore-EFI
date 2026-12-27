# OpenCore 配置说明

对应 `EFI/OC/config.plist` 当前内容。OpenCore 本体为 1.0.9 开发版（master，2026-12-25 构建）。配置包含 `PlatformInfo/Generic/DeviceColors`（空值）与 `UEFI/AppleInput/SimpleTextInputEx`（`Disabled`）。`ocvalidate` 需与 OpenCore 本体版本匹配，版本不匹配的校验器可能将这两个键报为未知 schema。

## ACPI

`ACPI → Add` 启用以下 3 个 SSDT（`Delete`、`Patch` 为空，`Quirks` 全部保持关闭）：

| 文件 | 用途 |
| --- | --- |
| `SSDT-CPUR.aml` | 修正 B550 / A520 主板的 CPU 定义，B550 必需 |
| `SSDT-EC-USBX-DESKTOP.aml` | 台式机用：模拟 EC，提供 USBX 供电属性 |
| `SSDT-SBUS-MCHC.aml` | 添加 `MCHC` 设备与 `BUS0`（SMBus） |

`ioreg` 中可见 `PLTF` 下的 `C000–C00B`（12 个处理器条目）、`EC`、`MCHC`、`BUS0`；USB 主机资源（`AppleUSBHostResources`）上可见 USBX 注入的 `kUSBSleepPowerSupply = 5100`、`kUSBSleepPortCurrentLimit = 2100` 等供电属性。

## Booter

`Booter → Quirks`：

| 项 | 值 | 说明 |
| --- | --- | --- |
| `AvoidRuntimeDefrag` | `true` | 修复时间、NVRAM、电源等运行时服务 |
| `RebuildAppleMemoryMap` | `true` | 生成 macOS 兼容的内存映射 |
| `EnableSafeModeSlide` | `true` | 安全模式下启用 slide |
| `ProvideCustomSlide` | `true` | 自定义 KASLR slide |
| `ProvideMaxSlide` | `0` | 默认 |
| `SyncRuntimePermissions` | `true` | 同步内存权限，固件需要 |
| `ResizeAppleGpuBars` | `0` | 开启 Resizable BAR 时把 GPU BAR 回落到 256 MB；未开启 ReBAR 也无害 |
| `SetupVirtualMap` | `false` | B550 按 Dortania 指南需禁用 |

其余项关闭（`EnableWriteUnprotector=false`、`DevirtualiseMmio=false` 等），`MmioWhitelist` 为空。

## DeviceProperties

`DeviceProperties → Add` 只有一条：

| 设备路径 | 属性 | 值 | 用途 |
| --- | --- | --- | --- |
| `PciRoot(0x0)/Pci(0x1,0x1)/Pci(0x0,0x0)` | `built-in` | `01000000` | NVMe 系统盘（MAXIO MAP1602），让 macOS 将其识别为内建磁盘 |

说明：

- 不为显卡注入 `CFG,CFG_USE_AGDC`：RX 6800 XT 使用 `agdpmod=pikera` 即可。`CFG,CFG_USE_AGDC=00` 仅用于特定高分辨率 DisplayPort 唤醒异常的排障，不是日常所需配置。
- 有线网卡 RTL8125B 为 `en0`，无需 DeviceProperties 注入。
- RX 6800 XT（`0x73bf`）原生受支持，不需要伪造 `device-id`。

## Kernel

### Kernel → Add

共 21 条条目，其中 `NVMeFix.kext` 禁用保留，其余 20 条启用（19 个顶层 kext + `RTLAirLinkFront` 插件）。加载顺序与版本：

| 顺序 | Bundle | 版本 | 启用 | MinKernel / MaxKernel |
| --- | --- | --- | --- | --- |
| 1 | `Lilu.kext` | 1.7.3 | 是 | — |
| 2 | `NVMeFix.kext` | 1.1.4 | 否（预留） | — |
| 3 | `RTLAirBridge.kext` | 1.1.1 | 是 | 25.0.0 / 25.99.99 |
| 4 | `IOSkywalkFamily.kext` | 1.0 | 是 | 23.0.0 / — |
| 5 | `IO80211FamilyLegacy.kext` | 1200.12.2b1 | 是 | 23.0.0 / — |
| 6 | `AMFIPass.kext` | 1.4.1 | 是 | — |
| 7 | `RTLAirLink.kext` | 1.1.1 | 是 | 25.0.0 / 25.99.99 |
| 8 | `RTLAirLink.kext/Contents/PlugIns/RTLAirLinkFront.kext` | 1.1.1 | 是 | 25.0.0 / 25.99.99 |
| 9 | `BlueToolFixup.kext` | 2.7.3 | 是 | 21.0.0 / — |
| 10 | `RealtekBluetoothFirmware.kext` | 1.0.2 | 是 | — |
| 11 | `VirtualSMC.kext` | 1.3.9 | 是 | — |
| 12 | `WhateverGreen.kext` | 1.7.2 | 是 | — |
| 13 | `AMDRyzenCPUPowerManagement.kext` | 0.7.2 | 是 | — |
| 14 | `SMCAMDProcessor.kext` | 1.0.1 | 是 | — |
| 15 | `SMCRadeonSensors.kext` | 2.4.0 | 是 | — |
| 16 | `AppleALC.kext` | 1.9.9 | 是 | — |
| 17 | `SimpleHDA.kext` | 1.0.3 | 是 | 25.0.0 / — |
| 18 | `AppleMCEReporterDisabler.kext` | 1.2 | 是 | — |
| 19 | `RTL812xLucy.kext` | 1.1.3 | 是 | — |
| 20 | `RestrictEvents.kext` | 1.1.7 | 是 | — |
| 21 | `USBMap.kext` | 1.0 | 是 | 19.0.0 / — |

各 kext 的作用、依赖和更新来源见 [kexts-drivers.md](kexts-drivers.md)。

### Kernel → Block

| Identifier | Strategy | MinKernel | 说明 |
| --- | --- | --- | --- |
| `com.apple.driver.AppleEthernetRL` | Exclude | 25.0.0 | macOS 26 自带的 RTL 网卡驱动，屏蔽以免与 `RTL812xLucy` 争抢 RTL8125 |
| `com.apple.iokit.IOSkywalkFamily` | Exclude | 23.0.0 | 屏蔽原版 IOSkywalkFamily，改用 RTLAirLink 配带的版本 |

RTLAirLink 文档提到，如果启动卡在 `boot-uuid-media`，可再把 `com.apple.driver.AppleSkywalkAVB` 加入 Block（Exclude，MinKernel 25.0.0）。当前没有该现象，未添加。

### Kernel → Emulate

- `DummyPowerManagement=true`（AMD 必需）
- `Cpuid1Data`、`Cpuid1Mask` 为空
- `MinKernel`、`MaxKernel` 为空

### Kernel → Patch

共 26 条，基于 [AMD_Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) 的 **`beta` 分支**（Tahoe 的 26.0+ `probeBusGated` 修复位于 `beta` 分支；`master` 分支只有单条 `12.0+`）。

与上游 `beta` 分支相比，本地有 3 处有意修改：

1. **物理核心数**：4 条 `algrey | Force cpuid_cores_per_package to constant (user-specified)` 的 `Replace` 值为 `06`（6 核，对应 5600X）。按 AMD_Vanilla README，这里要填物理核心数而不是线程数。
2. **PAT 补丁**：启用 Shaneee 版本（`10.13+` 与 `15.0+` 两条），禁用 Algrey 版本作为备选。AMD_Vanilla README 说明 Shaneee 版本可提升 AMD 显卡性能，但可能影响 HDMI/DP 音频；这台机器的 DP 音频工作正常。
3. **符号名**：`algrey | _cpuid_set_cpufamily | Force CPUFAMILY_INTEL_PENRYN | 11.3+` 的 `Base` 为 `_cpuid_set_info`（无尾随空格）。上游 `beta` 的 `patches.plist` 中该值为 `"_cpuid_set_info "`（末尾多一个空格），而 OpenCore 的符号查找使用精确字符串比较（`AsciiStrCmp`），带空格会导致该补丁在 11.3+（包括当前系统）被静默跳过；本配置的 `Base` 不带空格，补丁可以正常匹配并生效。

其它注意点：

- `Kernel/Patch` 中 `Count=0` 的含义是应用到所有匹配位置，不是禁用；PAT 补丁即使用 `Count=0`。
- `probeBusGated` 分为 `12.0-15.x`（MinKernel 21.0.0 / MaxKernel 24.99.99，Find `e0117200` → Replace `00000300`）与 `26.0+`（MinKernel 25.0.0 / MaxKernel 25.99.99，Find `e0117340` → Replace `00000200`）两条，与 `beta` 分支一致；`26.0+` 是 PR #212（2025-06-27 合并）加入的。
- `IOPCIIsHotplugPort | Fix PCI bus enumeration on AM5` 保持禁用（AM5 平台补丁）。
- 所有补丁的 `MaxKernel` 最大到 `25.99.99`（macOS 26 / Darwin 25）。

### Kernel → Quirks

| 项 | 值 | 说明 |
| --- | --- | --- |
| `ProvideCurrentCpuInfo` | `true` | AMD_Vanilla 必需 |
| `DisableLinkeditJettison` | `true` | Lilu / SimpleHDA 要求 |
| `CustomSMBIOSGuid` | `true` | 配合 `UpdateSMBIOSMode=Custom` 使用 |
| `DisableIoMapper` | `true` | 禁用 AppleVTD；RTL812xLucy 可在此模式稳定工作 |
| `PanicNoKextDump` | `true` | 保留 panic 信息 |
| `PowerTimeoutKernelPanic` | `true` | 减少电源相关 panic |
| `SetApfsTrimTimeout` | `0` | 非默认值；禁用开机挂载阶段 APFS TRIM（不影响进系统后运行）。非有意调优可改回 `-1` |

`XhciPortLimit=false`（由 USBMap 做端口映射）、`AppleCpuPmCfgLock/AppleXcpmCfgLock=false` 等 AMD 平台通常不需要的项保持关闭。

### Kernel → Scheme

`CustomKernel=false`、`FuzzyMatch=true`、`KernelArch=x86_64`、`KernelCache=Auto`。

## Misc

### Misc → Boot

| 项 | 值 | 说明 |
| --- | --- | --- |
| `ShowPicker` | `true` | 显示引导菜单 |
| `Timeout` | `5` | 5 秒后自动进入默认项，`0` 为不超时 |
| `PickerMode` | `External` | 使用 OpenCanopy 图形界面 |
| `PickerVariant` | `Auto` | 黑底自动选 `Acidanthera\GoldenGate`，浅灰底选 `Chardonnay` |
| `PickerAttributes` | `17` | `0x01` 卷图标 + `0x10` 鼠标指针控制 |
| `HideAuxiliary` | `true` | 主菜单隐藏辅助项，按空格展开（Recovery、Time Machine、Reset NVRAM、Toggle SIP 等） |
| `HibernateMode` | `None` | 不处理休眠状态 |
| `HibernateSkipsPicker` | `false` | 与 `HibernateMode=None` 及官方 Sample 默认一致 |
| `LauncherOption` | `Full` | 每次启动创建/更新最高优先级 UEFI 启动项指向 OpenCore；需要 `RequestBootVarRouting=true` |
| `LauncherPath` | `Default` | 指向 `OpenCore.efi` |
| `PollAppleHotKeys` | `true` | 支持引导热键 |
| `TakeoffDelay` | `0` | — |
| `PickerAudioAssist` | `false` | 不启用语音辅助 |
| `ConsoleAttributes` | `0` | 默认 |

### Misc → Security

- `SecureBootModel=Disabled`（RTLAirLink 要求）
- `Vault=Optional`、`DmgLoading=Signed`、`ScanPolicy=0`、`AllowSetDefault=true`、`BlacklistAppleUpdate=true`
- `ExposeSensitiveData=14`（`0x02` 版本变量 + `0x04` 菜单显示版本 + `0x08` OEM 信息变量；官方默认 `6`，多出的 `0x08` 无害，当前保留）
- `EnablePassword=false`、`AuthRestart=false`

### Misc → Debug / Serial / Entries / Tools

- Debug：`Target=0`（不写日志）、`DisplayLevel=2147483650`（`0x80000002`）、`HaltLevel=2147483648`（`0x80000000`）、`AppleDebug=false`、`ApplePanic=false`、`DisableWatchDog=true`、`LogModules="*"`
- Serial：`Init=false`、`Override=false`；`Custom` 为默认值，未启用
- `Entries`、`BlessOverride`、`Tools` 均为空

## NVRAM 与 boot-args

### NVRAM → Add

| GUID | 变量 | 值 | 说明 |
| --- | --- | --- | --- |
| `4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14` | `DefaultBackgroundColor` | `00000000` | 引导界面背景色，黑色（Syrah Black） |
| `4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102` | `revpatch` | `sbvmm,cpuname` | RestrictEvents：`sbvmm` 检测 OTA 更新，`cpuname` 显示正确 CPU 名称；不启用 `pci` 以免破坏增量更新校验，`revblock` 默认 `auto` 仍拦截 PCI/内存通知。也可写入 `boot-args`（优先级更高） |
| `7C436110-AB2A-4BBB-A880-FE41995C9F82` | `boot-args` | `alcid=31 agdpmod=pikera -amfipassbeta -btlfxallowanyaddr` | 见下表 |
| 同上 | `csr-active-config` | `03000000` | SIP 部分关闭（未签名 kext、文件系统保护关闭），`csrutil status` 显示 Custom Configuration |
| 同上 | `prev-lang:kbd` | `zh-Hans:252` | 默认语言与键盘布局 |
| 同上 | `run-efi-updater` | `No` | 禁止 macOS 触发 Apple 固件更新 |
| 同上 | `SystemAudioVolume` | `0x46`（十进制 70） | 系统音量 |
| 同上 | `ForceDisplayRotationInEFI` | `0` | 不旋转显示 |
| 同上 | `bluetoothExternalDongleFailed` | `00` | 蓝牙修复所需（RTLAirLink 蓝牙包要求） |
| 同上 | `bluetoothInternalControllerInfo` | 14 字节全 `00` | 同上 |

`boot-args`：

| 参数 | 作用 |
| --- | --- |
| `alcid=31` | AppleALC 使用布局 31（ALCS1200A，B550M Plus） |
| `agdpmod=pikera` | WhateverGreen 替换 board-id，解决 Navi 21 外接显卡黑屏/无输出 |
| `-amfipassbeta` | 让 AMFIPass 1.4.1 在 Tahoe 上工作，RTLAirLink 所需 |
| `-btlfxallowanyaddr` | BlueToolFixup 绕过 macOS 12.4+ 的蓝牙地址查重，Realtek 蓝牙方案需要 |

### NVRAM → Delete

- `4D1EDE05-…`：`DefaultBackgroundColor`
- `7C436110-…`：`boot-args`、`csr-active-config`、`ForceDisplayRotationInEFI`、`bluetoothExternalDongleFailed`、`bluetoothInternalControllerInfo`

OpenCore 处理 NVRAM 时先 Delete 再 Add，同名变量最终以 Add 的值为准。`UIScale` 不列入 Delete：`UEFI/Output/UIScale=0` 会在每次启动时自动计算并在输出初始化阶段写入该变量。

### NVRAM 其他

`LegacyOverwrite=false`、`WriteFlash=true`、`LegacySchema` 保留默认条目。

## PlatformInfo

- `Automatic=true`
- `UpdateDataHub=true`、`UpdateNVRAM=true`、`UpdateSMBIOS=true`
- `SystemProductName=MacPro7,1`
- `UpdateSMBIOSMode=Custom`，配合 `Kernel/Quirks/CustomSMBIOSGuid=true`
  - 这是双系统有意配置：macOS 读到注入的 `MacPro7,1` SMBIOS，Windows 读到固件原始 SMBIOS（真实硬件）。两个设置缺一不可，单独关闭 `CustomSMBIOSGuid` 会导致 macOS 读到真实 SMBIOS。
  - 代价是 Windows 下看不到 `MacPro7,1` 的信息，Boot Camp 等依赖 Apple SMBIOS 的功能不可用。
- `ProcessorType=1537`（`0x0601`，6 核非原生 CPU 的默认标识）
- `SpoofVendor=true`、`AdviseFeatures=false`、`MaxBIOSVersion=false`、`SystemMemoryStatus=Auto`、`UseRawUuidEncoding=false`、`CustomMemory=false`
- `DeviceColors` 为空数据（默认值）
- `SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM`：仓库中已脱敏；使用前请按 README 的说明生成自己的三码

## UEFI

### UEFI → Drivers

全部 `Enabled=true`、`LoadEarly=false`、无参数。

| 驱动 | 来源 | 版本/日期 | 作用 |
| --- | --- | --- | --- |
| `HfsPlus.efi` | Apple 原版（OcBinaryData） | 2023-01-04 | 读取 HFS+ 卷（安装盘、恢复盘等）；与 `OpenHfsPlus.efi` 功能相同，本配置只启用 `HfsPlus.efi` |
| `OpenCanopy.efi` | OpenCorePkg | 2026-12-25 | OpenCanopy 图形引导界面 |
| `OpenRuntime.efi` | OpenCorePkg | 2026-12-25 | OpenCore 运行时服务 |
| `ResetNvramEntry.efi` | OpenCorePkg | 2026-12-25 | 提供“Reset NVRAM”系统项（辅助项） |
| `ToggleSipEntry.efi` | OpenCorePkg | 2026-12-25 | 提供“Toggle SIP”项，切换 `csr-active-config`（辅助项） |

后四个驱动与 `OpenCore.efi` 都是 2026-12-25 的 1.0.9-dev 构建（与 Dortania nightly `OpenCorePkg-e1340b5` 哈希一致），应随 OpenCore 一起更新。`HfsPlus.efi` 为 OcBinaryData 最新版本（2023-01-04 后无更新需求），被 OpenCore 官方文档列为 Recommended；OpenCorePkg 自带的 `OpenHfsPlus.efi` 虽仍在维护，但官方文档注明其约慢 3 倍且未经过安全审计。两者二选一，不要同时加载。

### UEFI → APFS

`EnableJumpstart=true`、`HideVerbose=true`、`MinDate=20200306`、`MinVersion=1412101001000000`、`GlobalConnect=false`、`JumpstartHotPlug=false`。

### UEFI → Audio

- `AudioSupport=false`：不启用开机提示音和语音辅助
- `AudioDevice=PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x4)`：对应这台机器的 HDEF，路径正确，保留以便以后需要时开启
- `PlayChime=Auto`（`AudioSupport=false` 时不生效）；`AudioCodec=0`、`DisconnectHda=false`、`MaximumGain=-15`、`MinimumAssistGain=-30`、`SetupDelay=0` 等为默认值
- `AudioOutMask=-1`、`MinimumAudibleGain=-128` 是文档标注的 Failsafe 值；开启音频支持时可按实际 codec 输出节点调整
- `Resources/Audio` 已包含官方完整音频文件，启用后即可使用

### UEFI → Input 与 AppleInput

- `KeySupport=true`、`KeySupportMode=Auto`、`KeyForgetThreshold=5`、`TimerResolution=50000`、`KeySwap=false`、`KeyFiltering=false`
- `PointerSupport=false`：B550 固件原生指针协议正常，无需 OpenCore 内部指针驱动
- `PointerSupportMode=ASUS`：仅在 `PointerSupport=true` 时生效，当前为官方 Sample 默认值
- `AppleEvent=Builtin`、`KeyInitialDelay=50`、`KeySubsequentDelay=5`、`GraphicsInputMirroring=true`、`SimpleTextInputEx=Disabled`
- 引导界面的鼠标控制由 `Misc/Boot/PickerAttributes=17` 中的 `0x10` 提供，不依赖 `PointerSupport`

### UEFI → Output

- `Resolution=Max`、`TextRenderer=BuiltinGraphics`、`ProvideConsoleGop=true`、`InitialMode=Auto`
- `UIScale=0`：按分辨率自动决定缩放（横向×纵向 ≥ 4,000,000 用 2x，否则 1x）；2560×1440 为 1x，4K 为 2x
- `ConsoleFont=""`、`ConsoleMode=""`、`DirectGopRendering=false`、`GopPassThrough=Disabled` 等保持默认

### UEFI → Quirks 与其它

- `RequestBootVarRouting=true`（`LauncherOption=Full` 及“启动磁盘”功能需要）
- `ResizeGpuBars=-1`、`EnableVectorAcceleration=true`，其余保持默认/关闭
- `ProtocolOverrides` 均为关闭，`ReservedMemory`、`Unload` 为空，`ConnectDrivers=true`
