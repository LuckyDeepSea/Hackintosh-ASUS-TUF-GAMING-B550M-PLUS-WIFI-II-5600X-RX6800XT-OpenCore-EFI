# USB 端口定制（USBMap.kext）

## 为什么需要

macOS 对每个 XHCI 控制器的可用端口数量有限制，超过限制的端口不会正常工作；同时内部的板载蓝牙、AURA 灯等设备需要声明为内建（`UsbConnector=255`），否则可能被当作可移除设备或无法正常使用。

OpenCore 的 `Kernel → Quirks → XhciPortLimit` 在新版 macOS 上并不可靠，本配置保持 `XhciPortLimit=false`，改用无二进制代码的 `USBMap.kext`（`AppleUSBHostMergeProperties` 合并属性）为两个 USB 控制器注入精简后的端口表。

macOS 26 Tahoe 的 USB 端口映射要求在 `port`、`UsbConnector` 之外同时写入 `usb-port-number`、`usb-port-type`，控制器需要 `kUSBMuxEnabled=true`；本配置的 `USBMap.kext` 按该格式写入。

## 实现方式

- 位置：`EFI/OC/Kexts/USBMap.kext`（顶层 `CFBundleIdentifier: com.corpnewt.USBMap`，版本 1.0），只有 `Contents/Info.plist`，没有可执行文件。
- 两组 `IOKitPersonalities`：`MacPro7,1-PTXH` 与 `MacPro7,1-XHC0`。
  - `IOClass = AppleUSBHostMergeProperties`、`IOProviderClass = AppleUSBXHCIPCI`
  - 通过 `IOParentMatch → IOPropertyMatch → pcidebug` 匹配控制器：`PTXH` 为 `2:0:0`（`1022:43ee`），`XHC0` 为 `12:0:3`（`1022:149c`）
  - `model = MacPro7,1`，与当前 SMBIOS 机型一致
- `IOProviderMergeProperties` 包含 `kUSBMuxEnabled = true`、`port-count`、`ports`；每个端口写入 `UsbConnector`、`port`、`usb-port-type`、`usb-port-number` 和 `Comment`。
- `config.plist` 的 `Kernel → Add` 启用 `USBMap.kext`（`MinKernel = 19.0.0`），`Kernel → Quirks → XhciPortLimit = false`，并且只保留这一份 USB 映射 kext。
- `UsbConnector` 取值：`0` = USB 2.0 Type‑A，`3` = USB 3.x Type‑A，`9` = Type‑C（带切换，正反插对应同一组 ACPI 端口），`255` = 内建/其它（Internal）。
- 每个 USB 3.x 物理接口占用一个 USB 3 端口和一个 USB 2.0 伴随端口；Type‑C 口带切换时占用一组 SS + HS 端口。

## 核对结果（2026-12-19）

端口拓扑在 Windows 11 下用 USBToolBox 逐个物理接口插拔采集（USB3 U 盘插入各接口；Type‑C 用 USB‑C Hub 正反各插一次），整理为 macOS 26 Tahoe 格式后，在 macOS 26.7.3 + OpenCore 1.0.9（2026-12-18）下重启并通过 IOReg 核对已生效：

- 生效端口：`PTXH` 为 `SS01–SS03` + `HS01–HS08` 共 11 个；`XHC0` 为 `HS01–HS04` + `SS01–SS04` 共 8 个。两个控制器的 `name`、`port`、`usb-port-number`、`UsbConnector`、`usb-port-type` 均与 kext 内容一致，且都低于 macOS 单控制器 15 个端口上限。
- 板载设备位置正确：
  - `PTXH` port 9（`HS04`）：板载蓝牙 `Bluetooth USB Host Controller`（`13d3:3571`），类型 `255`
  - `PTXH` port 10（`HS05`）：`AURA LED Controller`（`0b05:1939`），类型 `255`
  - `PTXH` port 11（`HS06`）：主板前置 USB 2.0 排针（当前接入为 USB 2.0 Hub `05e3:0608`），类型 `255`。该 Hub 下游连接前置面板的 USB 2.0 接口，因此下游设备不需要单独映射，也不占用 15 个根端口额度；在前置面板两个 USB 2.0 口各插一个 U 盘时，macOS 均识别为独立存储设备。前置 USB 2.0 排针的接线可能直连或经过 Hub，具体以实际识别结果为准。
  - `XHC0` `HS01`/`HS02` 上连接的 USB 音频与键鼠 HUB 工作正常
- 后置 Type‑C 口正反插 Hub 均只出现 port 2 和伴随的 port 6，因此 `SS02`/`HS02` 标为 `UsbConnector=9`。
- 主板前置 USB 3.2 Gen1 扩展排针当前使用 1 个端口，对应 `PTXH` port 4/8（当前按 Type‑A 接线，类型 `3`）；排针的第二个端口（port 3/7）和未使用的 port 14 不写入映射，`PTXH` 的 `port-count` 为已启用端口中最大的 13。该排针也可以通过转接线连接前置 USB‑C 等接口，这类改动会改变实际端口或 `UsbConnector` 类型，需要重新采集并调整映射。
- AURA 灯在 macOS 下没有华硕灯控软件，无法调光调色；通过 IOReg 确认 `HS05` 上的 `AURA LED Controller` 存在、类型为 `255` 即可。

## 端口表（来自 USBMap.kext）

### PTXH（`1022:43ee`，`port-count = 13`）

| 名称 | port | UsbConnector | 说明 |
| --- | --- | --- | --- |
| `SS01` | 1 | 3 | 后置 USB 3.2 Gen2 Type‑A 的 USB3 端口 |
| `SS02` | 2 | 9 | 后置 USB 3.2 Gen2 Type‑C 的 USB3 端口 |
| `SS03` | 4 | 3 | 主板前置 USB 3.2 Gen1 扩展排针端口（当前接 Type‑A，USB3） |
| `HS01` | 5 | 3 | 后置 USB 3.2 Gen2 Type‑A 的 USB2 伴随端口 |
| `HS02` | 6 | 9 | 后置 USB 3.2 Gen2 Type‑C 的 USB2 伴随端口 |
| `HS03` | 8 | 3 | 主板前置 USB 3.2 Gen1 扩展排针端口的 USB2 伴随端口 |
| `HS04` | 9 | 255 | 内建蓝牙（RTL8852BE，`13d3:3571`） |
| `HS05` | 10 | 255 | 内建 AURA LED（`0b05:1939`） |
| `HS06` | 11 | 255 | 主板前置 USB 2.0 排针（当前接入 USB 2.0 Hub `05e3:0608`） |
| `HS07` | 12 | 0 | 后置 USB 2.0 Type‑A |
| `HS08` | 13 | 0 | 后置 USB 2.0 Type‑A |

未映射：port 3/7（主板前置 USB 3.2 Gen1 扩展排针的第二个端口）、port 14（未使用）。

### XHC0（`1022:149c`，`port-count = 8`）

| 名称 | port | UsbConnector | 说明 |
| --- | --- | --- | --- |
| `HS01` | 1 | 3 | 后置 USB 3.2 Gen1 Type‑A 的 USB2 伴随端口（对应 `SS01`） |
| `HS02` | 2 | 3 | 后置 USB 3.2 Gen1 Type‑A 的 USB2 伴随端口（对应 `SS02`） |
| `HS03` | 3 | 3 | 后置 USB 3.2 Gen1 Type‑A 的 USB2 伴随端口（对应 `SS03`） |
| `HS04` | 4 | 3 | 后置 USB 3.2 Gen1 Type‑A 的 USB2 伴随端口（对应 `SS04`） |
| `SS01` | 5 | 3 | 后置 USB 3.2 Gen1 Type‑A 的 USB3 端口 |
| `SS02` | 6 | 3 | 后置 USB 3.2 Gen1 Type‑A 的 USB3 端口 |
| `SS03` | 7 | 3 | 后置 USB 3.2 Gen1 Type‑A 的 USB3 端口 |
| `SS04` | 8 | 3 | 后置 USB 3.2 Gen1 Type‑A 的 USB3 端口 |

## 维护与重新生成

- 更换主板、改变主板前置排针接线或在内部 USB 接口接入新设备时，需要重新生成映射。前置 USB 2.0 排针可能直连或经过 Hub，前置 USB 3.2 Gen1 扩展排针也可能通过转接线连接 USB‑C 等接口，接线不同则端口和 `UsbConnector` 可能变化，不能直接套用本映射。
- 在 Windows 10/11 下用 [USBToolBox](https://github.com/USBToolBox/tool) 的 `Windows.exe` 采集：设置里开启原生 Apple 类，按 `D` 进入发现后把 USB3 U 盘依次插入每个物理接口（USB3 口插一次即可带出 USB2/USB3 伴随端口；Type‑C 口正反各插一次；板载蓝牙、AURA 等已连接设备会直接列出），完成后按 `S` 检查端口类型并按 `K` 生成，机型填 `MacPro7,1`。
- 生成或编辑 macOS 26 的 `USBMap.kext` 时，确保每个端口同时包含 `port`/`UsbConnector` 与 `usb-port-number`/`usb-port-type`，控制器带 `kUSBMuxEnabled=true`；也可以用最新 [CorpNewt USBMap](https://github.com/corpnewt/USBMap)（或运行 `USBMapInjectorEdit` 的 `U. Update Keys for macOS 26 (Tahoe)`）处理键名。
- 只保留一份 USB 映射 kext；替换时同步更新 `config.plist → Kernel → Add` 的 `BundlePath`，保持 `XhciPortLimit=false`。如果以后更换 SMBIOS 机型，需要把 kext 里的 `model` 改成对应机型。
- 验证：
  ```bash
  ioreg -p IOService -l -w0 -r -c AppleUSBXHCIPCI | grep -E '^[ |]*[+-]+o (PTXH|XHC0|HS[0-9]+|SS[0-9]+)@|"UsbConnector" =|"port" =|"usb-port-type" =|"usb-port-number" ='
  ioreg -p IOUSB -l -w0
  ```
  正常情况下 `PTXH` 显示 `SS01–SS03` + `HS01–HS08`，`XHC0` 显示 `HS01–HS04` + `SS01–SS04`。
