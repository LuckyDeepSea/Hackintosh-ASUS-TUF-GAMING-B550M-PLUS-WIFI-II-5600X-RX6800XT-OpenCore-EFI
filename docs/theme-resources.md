# 主题与 Resources

## 主题选择方式

OpenCore 的引导界面由 `OpenCanopy.efi`（`UEFI → Drivers`）提供，主题相关设置分布在几个不同位置：

| 配置 | 位置 | 当前值 | 说明 |
| --- | --- | --- | --- |
| `PickerMode` | `Misc → Boot` | `External` | 使用 OpenCanopy 图形界面 |
| `PickerVariant` | `Misc → Boot` | `Auto` | 图标集目录名（相对 `Resources/Image`） |
| `PickerAttributes` | `Misc → Boot` | `17` | `0x01` 卷图标 + `0x10` 鼠标指针控制 |
| `DefaultBackgroundColor` | NVRAM `4D1EDE05-…` | `00000000` | 背景色：黑色（Syrah Black） |
| `UIScale` | `UEFI → Output` | `0` | 按分辨率自动缩放 |
| `HideAuxiliary` | `Misc → Boot` | `true` | 辅助项按空格显示 |
| 图标/字体/标签/音频 | `EFI/OC/Resources` | — | 主题资源文件 |

## 可用的图标集

Resources 中包含官方 `acidanthera/OcBinaryData` 提供的三套图标，均位于 `Resources/Image/Acidanthera/` 下：

| 目录 | 风格 | 图标数 |
| --- | --- | --- |
| `GoldenGate` | macOS 11（Big Sur）风格，最新的一套 | 26 个官方图标 + 自定义 `Background.icns` |
| `Syrah` | OS X 10.10（Yosemite）风格 | 26 个官方图标 |
| `Chardonnay` | Mac OS X 10.4（Tiger）风格 | 26 个官方图标 |

`PickerVariant=Auto` 的选择规则（OpenCanopy 源码逻辑）：

- 背景色为 `00000000`（Syrah Black，黑色）→ `Acidanthera\GoldenGate`；
- 背景色为 `BFBFBF00`（Light Gray，浅灰）→ `Acidanthera\Chardonnay`。

当前背景色为黑色，因此实际显示的是 **GoldenGate** 主题。

如需固定主题，把 `PickerVariant` 直接设为 `Acidanthera\GoldenGate`、`Acidanthera\Syrah` 或 `Acidanthera\Chardonnay` 即可；固定后不再受背景色影响。

切换背景色：修改 `NVRAM → Add → 4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14 → DefaultBackgroundColor`（4 字节 BGRA，黑色 `00000000`，浅灰 `BFBFBF00`，也可以填任意颜色）。该变量同时定义 macOS `boot.efi` 界面背景色。

`Background.icns`：`GoldenGate` 目录下有一张 3840×2160 的自定义背景图，官方 OcBinaryData 仓库没有这个文件。保留它不影响其它主题，删除后会退回使用纯背景色。

## Resources 目录内容

| 目录 | 内容 |
| --- | --- |
| `Audio` | 官方 OcBinaryData 的 362 个 `.mp3` 音频文件（提示音、多语言 VoiceOver 等）。当前 `AudioSupport=false`、`PickerAudioAssist=false`，不会播放 |
| `Font` | `Font_1x.bin/.png`、`Font_2x.bin/.png`（OpenCanopy 标签文字位图）以及 `Terminus.hex`、`TerminusCore.hex`（`ConsoleFont` 可选字体） |
| `Image/Acidanthera/` | 三套主题图标（见上） |
| `Label/` | 13 组预渲染标签（每组 1x `.lbl` 与 2x `.l2x`，共 26 个文件），包括 `FirmwareSettings`、`NetworkBoot` 等 |

图标与标签来自官方 `OcBinaryData` 最新 master（截至 2026-12-06，`Image: Add SdCard.icns`），包含 `FirmwareSettings`、`NetworkBoot`、`OpticalDrive`、`SdCard` 等图标，`Chardonnay/ExtHardDrive.icns` 为 Apple 原版样式。

更新 Resources 时：从 [OcBinaryData](https://github.com/acidanthera/OcBinaryData) 取 `Resources/Image`、`Resources/Label`、`Resources/Font`、`Resources/Audio`，覆盖前备份 `Image/Acidanthera/GoldenGate/Background.icns`，同步后删除 `Resources` 下可能出现的 `.DS_Store`。

注意 OCAT 的同步功能使用的是 OCAT 仓库自带的 `Database/EFI/OC/Resources`（较早的资源快照），并非 OcBinaryData 最新 master；OCAT 同步可能把部分文件回退成旧版本（例如 `Chardonnay/ExtHardDrive.icns`），并额外带入官方 OcBinaryData 中不存在的 `Audio/OCEFIAudio_VoiceOver_Boot.wav`。使用 OCAT 同步后，应以 OcBinaryData master 为准核对、覆盖被回退的文件并删除多余文件，只保留自定义 `Background.icns`。

## 元数据文件

`EFI/BOOT` 与 `EFI/OC` 目录下各有两份隐藏文件：

| 文件 | 内容 | 作用 |
| --- | --- | --- |
| `.contentFlavour` | `OpenCore` | 标识 OpenCore 引导条目的图标风味 |
| `.contentVisibility` | `Disabled` | 在 OpenCanopy 菜单中隐藏 OpenCore 自身条目 |

`.contentVisibility` 文件放错位置或文件名被改动后，OpenCore 自身启动项可能会出现在引导菜单里。若它被工具按 FAT32 8.3 短文件名改写成类似 `CONTEN~2.--0` 的名称，文件会失效；往 FAT32 EFI 分区拷贝文件时请检查这两个文件名与内容（内容应为 8 字节 `Disabled`，无换行）。这些文件是合法配置，`.gitignore` 中未做忽略，需要纳入版本管理。

## 界面缩放

`UEFI → Output → UIScale=0` 时，OpenCore 按当前分辨率自动计算并写入 NVRAM 的 `UIScale` 变量：

- 横向像素 × 纵向像素 ≥ 4,000,000 → `2`（HiDPI，2x）
- 否则 → `1`

实际值可在进入系统后用 `nvram 4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14:UIScale` 查看。也可以手动把 `UIScale` 设为 `1` 或 `2`。`UIScale` 未列入 `NVRAM → Delete`，因为每次启动都会重新计算并写入。
