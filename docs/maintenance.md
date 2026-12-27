# 更新、验证与注意事项

## 更新 OpenCore

当前 `OpenCore.efi`、`BOOTx64.efi` 及 `Drivers/OpenCanopy.efi`、`OpenRuntime.efi`、`ResetNvramEntry.efi`、`ToggleSipEntry.efi` 均为 1.0.9 开发版（master，2026-12-25 构建，对应 `OpenCorePkg-e1340b5`）。官方 GitHub Releases 最新正式版为 1.0.8（2026-09-27）。

- 升级时，`OpenCore.efi`、`BOOTx64.efi`、上述 OpenCorePkg 驱动以及 `Resources` 整套换成同一版本。
- `HfsPlus.efi` 是 Apple 原版 HFS+ 驱动，不由 OpenCorePkg 发布包提供，来自 OcBinaryData 的 `Drivers/HfsPlus.efi`（当前已是 OcBinaryData 最新版，2023-01-04 后无更新需求），升级 OpenCore 时保留即可。OpenCorePkg 另带开源替代品 `OpenHfsPlus.efi`，官方文档注明其约慢 3 倍且未经过安全审计，两者择一使用，不要同时加载。
- 配置使用 `PlatformInfo/Generic/DeviceColors`（空数据）与 `UEFI/AppleInput/SimpleTextInputEx`（`Disabled`）；`ocvalidate` 需使用与 OpenCore 本体匹配的版本。当前配置已用 `OpenCorePkg-e1340b5` 自带的 1.0.9 `ocvalidate` 校验，结果为 `No issues found`。
- 官方 1.0.9 正式版发布后，可整套替换并重新运行匹配版本的 `ocvalidate`。

## 更新 AMD_Vanilla 内核补丁

`Kernel → Patch` 的 26 条补丁对应 [AMD_Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) 的 **`beta` 分支**。

- `master` 分支的 `patches.plist` 只有单条 `probeBusGated | 12.0+`（Min 21.0.0 / Max 25.99.99，Find `e0117200` → Replace `00000300`），不含 macOS 26 所需的字节修改。
- `beta` 分支包含 PR #212（2025-06-27 合并）拆分的两条：
  - `probeBusGated | 12.0-15.x`：Min 21.0.0 / Max 24.99.99，Find `e0117200` → Replace `00000300`
  - `probeBusGated | 26.0+`：Min 25.0.0 / Max 25.99.99，Find `e0117340` → Replace `00000200`
  PR 说明指出，macOS 26 Tahoe 上该补丁字节不匹配会导致 2.5GbE、NVMe、USB 控制器等设备失效。

同步上游时从 `beta` 分支取 `patches.plist`，并保留 3 处本地修改：

1. 4 条 `Force cpuid_cores_per_package` 的 `Replace` 为 `06`（5600X 的 6 个物理核心）；
2. PAT 启用 Shaneee 版本（`10.13+`、`15.0+`），Algrey 版本禁用；
3. `_cpuid_set_cpufamily | 11.3+` 的 `Base` 为无尾随空格的 `_cpuid_set_info`（上游带空格，OpenCore 精确匹配会跳过该补丁）。

`ProvideCurrentCpuInfo=true` 必须保持启用。

## 更新 RTLAirLink（Wi‑Fi / 蓝牙栈）

当前版本：`RTLAirLink.kext`、`RTLAirBridge.kext`、`RTLAirLinkFront.kext` 均为 1.1.1（2026-12-18 发布）。

该版本在进程私有 COW 页修补 `bluetoothd` / `wifip2pd`，不修改共享 APFS 页，避免 APFS 哈希校验失败导致的 `bluetoothd` SIGBUS 崩溃循环（`FS pagein error: 94 Bad message`）以及 Wi‑Fi/蓝牙同时失效；同时包含单次 `STATUS 621` HCI 超时恢复、`0BDA:B86A`（RTL8852BE‑VT）蓝牙支持。

升级方法：

1. 从 [RTLAirLink Releases](https://github.com/xnpty/RTLAirLink/releases) 下载最新 `RTLAirLink-<版本>-x86_64.zip`，核对 `SHA256SUMS`。
2. 替换 `EFI/OC/Kexts/RTLAirLink.kext`（包含内部的 `Contents/PlugIns/RTLAirLinkFront.kext`）和 `EFI/OC/Kexts/RTLAirBridge.kext`，三者必须来自同一版本（Bridge 与 Front 通过 UUID 绑定）。
3. 发布包同时带有验证过的 `Lilu.kext`、`AMFIPass.kext`、`IOSkywalkFamily.kext`、`IO80211FamilyLegacy.kext`、`BlueToolFixup.kext`、`RealtekBluetoothFirmware.kext`。当前这些组件的版本为 Lilu 1.7.3、AMFIPass 1.4.1、IOSkywalkFamily 1.0、IO80211FamilyLegacy 1200.12.2b1、BlueToolFixup 2.7.3、RealtekBluetoothFirmware 1.0.2，与发布包一致或同版本（Lilu 二进制为不同构建但同版本号），可只更新 RTLAirLink / RTLAirBridge 两个 kext。
4. 同步更新 `Kernel → Add` 中对应条目的 `Comment` 版本号。
5. 通过官方安装器操作时可先加 `--efi <EFI路径> --dry-run` 预览（安装器会自动备份到 `~/Downloads/RTLAirLink-Backups/`）；若需要蓝牙扩展（注入 `0BDA:B86A`）用 `--with-bluetooth`。

配置保持不变的部分：

- 加载顺序：Lilu → RTLAirBridge → IOSkywalkFamily → IO80211FamilyLegacy → AMFIPass → RTLAirLink → RTLAirLinkFront → BlueToolFixup → RealtekBluetoothFirmware；
- `MinKernel 25.0.0 / MaxKernel 25.99.99`（Bridge / Link / Front），`IOSkywalkFamily` / `IO80211FamilyLegacy` 的 `MinKernel 23.0.0`；
- `Kernel → Block`：`com.apple.iokit.IOSkywalkFamily`（Exclude，23.0.0+）、`com.apple.driver.AppleEthernetRL`（Exclude，25.0.0+）；
- `SecureBootModel=Disabled`，`boot-args` 中的 `-amfipassbeta`、`-btlfxallowanyaddr`；
- NVRAM 中 `bluetoothExternalDongleFailed=00`、`bluetoothInternalControllerInfo` 全 0；
- 不加载 `BroadTek.kext`。

其它：

- RTLAirLink 仅支持 macOS Tahoe 26（Darwin 25.x）。
- 如果启动卡在 `boot-uuid-media`，按 RTLAirLink 文档可把 `com.apple.driver.AppleSkywalkAVB` 加入 `Kernel → Block`（Exclude，MinKernel 25.0.0）。当前未添加。

## 更新声卡相关（AppleALC / SimpleHDA）

当前版本：`AppleALC.kext` 1.9.9，`SimpleHDA.kext` 1.0.3。

- `AppleALC`：从 [Acidanthera Releases](https://github.com/acidanthera/AppleALC/releases) 更新。官方版自 1.9.6 起包含 `ALCS1200A` 的布局 31（`Custom ALCS1200A Asus B550M Plus by ycg31`），当前 1.9.9 中该条目仍在（ConfigData 136 字节，Wake `01470c0201b70c02`）。`alcid=31` 保持不变，无需另外添加定制 kext。
- `SimpleHDA`：从 [laobamac/SimpleHDA Releases](https://github.com/laobamac/SimpleHDA/releases) 下载，当前使用稳定版 1.0.3（官方另有 1.0.4-alpha，未采用）。升级时直接替换 `SimpleHDA.kext` 并重启，保持 `Kernel → Add` 中的 `MinKernel=25.0.0`、`Lilu ≥ 1.7.1`、`DisableLinkeditJettison=true`。外置 AppleALC 可以继续保留，两者同时启用时由 SimpleHDA 恢复 AppleHDA、AppleALC 执行布局补丁。
- SimpleHDA 1.0.3 支持 `shdaid=X`（优先于 `alcid`）与 `-shdavd` 通用后端等，当前均未使用；`AudioSupport=false` 表示不开机提示音，与声卡驱动无关。

## 其它 kext

- 各 kext 的用途与版本见 [kexts-drivers.md](kexts-drivers.md)。除 RTLAirLink 配套的组件外，多数来自 Acidanthera 官方仓库的最新开发构建，版本号可能比 Releases 页面高。
- `NVMeFix.kext` 保持 `Enabled=false`：当前 MAP1602 硬盘原生工作正常，以后更换其它 NVMe（例如三星某些型号出现卡顿、超时 panic）时再考虑启用。
- `USBMap.kext` 与当前主板的物理端口绑定；更换主板、改变主板前置排针接线或在内部 USB 接口接入新设备时需重新生成。该 kext 按 macOS 26 Tahoe 的 USB 端口映射格式写入，只保留这一份 USB 映射 kext；端口清单与重新生成方法见 [usb-mapping.md](usb-mapping.md)。

## 主题与 Resources

- 更新来源：[OcBinaryData](https://github.com/acidanthera/OcBinaryData)。同步 `Resources/{Image,Label,Font,Audio}`，保留 `Image/Acidanthera/GoldenGate/Background.icns`，同步完删除 `Resources` 下的 `.DS_Store`。
- `Resources/Audio` 为官方 OcBinaryData 的 362 个 `.mp3` 文件；当前 `AudioSupport=false`、`PickerAudioAssist=false`，不会播放。
- OCAT 的资源同步使用 OCAT 仓库自带的 `Database/EFI/OC/Resources`（较早的资源快照），可能把官方文件覆盖成旧版本（例如 `Chardonnay/ExtHardDrive.icns`），并额外带入官方 OcBinaryData 中不存在的 `OCEFIAudio_VoiceOver_Boot.wav`。使用 OCAT 同步后，应以 OcBinaryData 最新 master 为准核对并覆盖，只保留自定义 `Background.icns`。
- 主题、背景色、缩放等设置见 [theme-resources.md](theme-resources.md)。

## 已知取舍与注意事项

- **`SetApfsTrimTimeout=0`**：非默认值（默认 `-1`），只禁用开机挂载阶段的 APFS TRIM，不影响进入系统后的正常运行；如无此需求可改为 `-1`。
- **`ExposeSensitiveData=14`**：比官方默认 `6` 多暴露一项 OEM 信息 UEFI 变量；无实际危害，按当前偏好保留，想回到默认可改为 `6`。
- **`UEFI/Audio` 关闭**：`AudioSupport=false`、`PickerAudioAssist=false`，不使用开机提示音和语音辅助。`AudioDevice` 路径已指向这台机器的 HDEF，需要时把 `AudioSupport` 改为 `true` 即可；`Resources/Audio` 文件齐全。
- **双系统 SMBIOS**：`UpdateSMBIOSMode=Custom` + `CustomSMBIOSGuid=true` 是为了让 Windows 看到真实硬件。若改为默认的 `Create` / `false`，Windows 也会读到 `MacPro7,1` 的 SMBIOS。
- **`HideAuxiliary=true`**：Reset NVRAM、Toggle SIP、Recovery、Time Machine 在主菜单隐藏，按空格展开；如果希望直接显示，把该项改为 `false`。
- **系统 OTA 更新检测与增量更新**：`MacPro7,1` 的 T2 机型限制导致 Pallas 对黑苹果默认硬件型号不下发更新，需由 `RestrictEvents.kext` + NVRAM `revpatch=sbvmm,cpuname` 让 `softwareupdated` 以 `VMM-x86_64` 查询更新；`cpuname` 保留正确 CPU 名称，默认 `revblock=auto` 仍拦截 PCI/内存通知。不要启用 `auto`/`pci`：`pci` 补丁会改写 `System Information.app` 页内容，导致增量更新 BOM 校验失败（`MSU_ERR_FILESYSTEM_DOESNT_VERIFY` / `FullReplacementRequired`），只能下载约 18 GB 完整包。
- **三码**：`config.plist` 中的 SMBIOS 三码已脱敏；使用前请生成自己机器的三码（见 README）。
- **FAT32 拷贝**：确认 `EFI/BOOT/.contentVisibility`、`EFI/OC/.contentVisibility` 拷贝后文件名与内容保持完整（应为 8 字节 `Disabled`）。

## 重启后验证清单

- [ ] 能正常进入 macOS，SMBIOS 显示 `MacPro7,1`（使用自己的三码）。
- [ ] 引导界面主题正常（黑底 GoldenGate），鼠标可操作；按空格可看到 Reset NVRAM、Toggle SIP。
- [ ] BIOS 启动项中 `OpenCore` 位于第一（`LauncherOption=Full`）。
- [ ] `nvram 4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14:UIScale` 有正常输出（OpenCore 按当前分辨率自动计算为 1 或 2）。
- [ ] `nvram 4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102:revpatch` 显示 `sbvmm,cpuname`，系统更新能检测到 macOS 26.x 新版本并优先提供增量包。
- [ ] 内建声卡输出、输入/麦克风正常（AppleALC 1.9.9 布局 31 + SimpleHDA 1.0.3）；DP 音频正常。
- [ ] GPU 硬件加速正常，双显示器（DisplayPort）输出正常，睡眠/唤醒正常。
- [ ] 有线网卡 RTL8125B 为 `en0` 且工作正常。
- [ ] Wi‑Fi（RTLAirLink 1.1.1）与蓝牙（`13d3:3571`）正常，蓝牙可配对；长时间使用未出现 `bluetoothd` 反复崩溃或 `FS pagein error: 94`。
- [ ] NVMe 系统盘显示为内建盘。
- [ ] `USBMap.kext` 生效：`PTXH` 显示 `SS01–SS03` + `HS01–HS08`，`XHC0` 显示 `HS01–HS04` + `SS01–SS04`；逐口确认前后置 USB 口、板载蓝牙（`HS04`）、AURA 灯（`HS05`）及蓝牙、音频、键鼠 HUB 正常；异常时按 [usb-mapping.md](usb-mapping.md) 重新核对映射。
- [ ] `plutil -lint EFI/OC/config.plist` 返回 OK。
