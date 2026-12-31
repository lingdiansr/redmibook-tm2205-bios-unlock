# Redmi Book 14 (TM2205) BIOS 隐藏菜单解锁

> 通过 SREP 在内存中解除 BIOS 选项压制，解锁隐藏的 `Advanced` 菜单及其下的
> `System Agent (SA) Configuration` / `Graphics Configuration` 设置。
>
> Unlock hidden BIOS setup pages on Xiaomi Redmi Book 14 (TM2205, BIOS
> `RMAAD4B1P0808`) using SREP in-memory patching. No flash write, no brick risk.

---

## ✅ 测试成功机型

| 项目 | 值 |
|---|---|
| **机型** | **Xiaomi Redmi Book 14** |
| **主板型号** | `TM2205` |
| **BIOS 版本** | **`RMAAD4B1P0808`**（BIOS Date `09/12/2024`）|
| **CPU** | Intel Core i5-12450H |
| **核显** | Intel UHD Graphics (`8086:46a3`) |
| **实测外接显卡** | AMD Radeon RX 7800 XT (`1002:747e`)，OCuLink |
| **实测结果** | ✅ **成功** —— 出现 `Advanced` 菜单，`Primary Display` 改为 `IGFX` 后，接 eGPU 时引导画面仍在内屏 |

> ⚠️ **本配置仅适用于上述机型与 BIOS 版本。**
> 换到其他型号或 BIOS 版本：轻则无效（找不到匹配字节），重则可能改到错误位置导致界面错乱或卡死。
> 若需用于其他机器，必须重新分析该机器的固件，**不能直接套用本配置**。

---

## 一、这个工具能做什么

通过 **SREP（SmokelessRuntimeEFIPatcher）** 在内存中解除 BIOS 界面的选项压制，
让你看到并修改厂商隐藏的设置项。

**本机已实测：**

- 左侧菜单第 4 项 `Boot` 被替换为 **`Advanced`**（`Boot` 菜单不可见，但 F12 启动菜单仍可用）
- `Advanced` → `System Agent (SA) Configuration` → `Graphics Configuration`
  - **`Primary Display`** 改为 **`IGFX`** 并保存后，接上 hdmi/DP 无输出的 7800 XT：
    POST / BIOS / GRUB 画面仍显示在本机 2880x1800 内屏上
- 内核侧验证：`simpledrm` → `i915drmfb`（180x56，对应 2880x1800），`card1-eDP-1` 为 `connected` + `enabled`，eGPU 的 `amdgpu` 没有接管 framebuffer

**固件内确认存在、解锁后可能露出的图形相关表单项：**

- `Graphics Configuration` / `Display Configuration`
- `Primary Display` / `Internal Graphics`
- `DVMT Pre-Allocated`
- `Above 4GB MMIO BIOS assignment` / `Memory Remap above 4GB`
- `PCIE Resizable BAR Support`
- `Enable Display Audio Link in Pre-OS` 等

> 这些字符串已在 P0808 的 `SetupUtility` 中确认存在，但具体哪些项实际显示取决于表单条件。
> 本机唯一实测修改成功的是 `Primary Display = IGFX`（并确认引导仍走内屏、eGPU 的 ReBAR 工作正常）。

**典型用途：**

- 外接 eGPU（如 OCuLink 显卡）时，避免 POST/BIOS/GRUB 画面被送到外接显卡，保持在内屏
- 调整核显/显示相关选项
- 查看其它被 `EFI_IFR_SUPPRESS_IF` 压制的隐藏设置

**重要特性：**

- 补丁**只作用于内存**，不写入 SPI Flash，**重启后自动消失**
- 因此**不会因补丁本身变砖**，最坏情况是卡住，强制重启即可恢复
- 但你在 BIOS 里修改并保存的设置会**持久生效**

---

## 二、准备工作

需要的东西：

1. 一个 U 盘（1 GB 足够，FAT32）
2. 本仓库的 `RedmiBook_TM2205_BIOS_Unlock.zip`（或直接使用 `EFI/`、`SREP.efi`、`SREP_Config.cfg`、`startup.nsh`）
3. 能进 BIOS 的 Redmi Book 14 / TM2205

开始前请确认：

- [ ] 笔记本电量在 30% 以上（最好接电源）
- [ ] 保存工作，关闭正在运行的程序
- [ ] 确认 BIOS 版本是 **`RMAAD4B1P0808`**（Linux 下 `cat /sys/class/dmi/id/bios_version`）
- [ ] 拔掉外接显卡（OCuLink/eGPU），先在不插 eGPU 的状态下修改 BIOS 设置

---

## 三、第一步：关闭安全启动（Secure Boot）

UEFI Shell（`BOOTX64.EFI`）和 `SREP.efi` 都不是微软签名程序，Secure Boot 开启时无法引导。

Linux 下检查：

```bash
mokutil --sb-state
# SecureBoot disabled
```

如果不是 disabled：

1. 关机，开机时连续按 `F2` 进入 BIOS
2. 找到 **Security → Secure Boot**，设为 Disabled
3. `F10` 保存退出

本机测试时已处于 `SecureBoot disabled` + `Setup Mode`，无需额外处理。

---

## 四、第二步：制作 U 盘

### 方法一：全新 U 盘

1. 格式化为 **FAT32**
2. 把 `RedmiBook_TM2205_BIOS_Unlock.zip` 解压到 U 盘**根目录**
3. 确认根目录结构为：

```
U盘根目录/
├── EFI/
│   └── BOOT/
│       └── BOOTX64.EFI
├── SREP.efi
├── SREP_Config.cfg
├── startup.nsh
└── README.md
```

### 方法二：用现成的 U 盘

若 U 盘里已有文件，只需把以上文件复制到根目录即可；不要覆盖或删除无关文件。

> 不要给 `startup.nsh` 改名。SREP 的配置只在启动 UEFI Shell 时需要；修改 BIOS 后设置会保存，以后不需要 U 盘。

---

## 五、第三步：从 U 盘启动

1. 关机
2. 插入 U 盘
3. 开机，出现 Xiaomi Logo 前连续按 **`F12`**，进入启动菜单
4. 选择 **`UEFI: <你的U盘>`**（不要选 Legacy/USB 不带 UEFI 的项）

进入 UEFI Shell 后：

- `startup.nsh` 会自动执行，运行 `SREP.efi`
- 若停在 Shell 提示符（如 `FS0:\>`），手动输入：

```sh
fs0:
SREP.efi
```

找不到文件时：

```sh
map -r
```

查看各分区，找到有 `SREP.efi` 的分区后 `fsN:` 再 `SREP.efi`。

SREP 会打印补丁日志，然后自动进入 BIOS 设置界面。

---

## 六、第四步：找到并修改设置

### 操作路径

```
左侧菜单第 4 项：Advanced   （原本是 Boot）
  └─ System Agent (SA) Configuration
       └─ Graphics Configuration
            ├─ Primary Display            ← 改成 IGFX
            ├─ Internal Graphics          ← Enabled
            ├─ Above 4GB MMIO BIOS assignment
            └─ PCIE Resizable BAR Support
```

如果找不到 `System Agent (SA) Configuration`，可在 `Advanced` 下的
`Graphics Configuration` 或 `PCH-IO Configuration` 里找；不同 BIOS 版本层级可能略有差异。

### 具体步骤

1. 进入 `Advanced` → `System Agent (SA) Configuration` → `Graphics Configuration`
2. **`Primary Display` → `IGFX`**（让 UEFI GOP 优先使用核显，引导画面留在内屏）
3. **`Internal Graphics` → `Enabled`**
4. 可选/按需：
   - `Above 4GB MMIO BIOS assignment` → `Enabled`
   - `PCIE Resizable BAR Support` → `Enabled`
   - `Above 4GB MMIO BIOS assignment` / `Memory Remap above 4GB` 相关项保持 Enabled
5. **`F10` 保存并退出**，重启后拔掉 U 盘
6. 关机，再插上 eGPU（OCuLink 7800 XT），开机观察 POST/BIOS/GRUB 是否仍在内屏

> 本机出厂或当前设置中，ReBAR / Above 4GB 实际已经启用，无需重复修改。

---

## 七、第五步：验证是否成功

### 内屏引导验证（Linux）

接上 eGPU 启动后：

```bash
# 看启动早期帧缓冲切换：应为 simpledrm -> i915drmfb
journalctl -k -b | grep -iE 'simpledrm|i915.*fb0|simple-framebuffer'

# 内屏应属于 iGPU (card1)，状态 connected + enabled
cat /sys/class/drm/card1-eDP-1/status
cat /sys/class/drm/card1-eDP-1/enabled

# eGPU 应在 AMD 卡上，且 amdgpu 没有输出/CRTC 接管
lspci -nn | grep -Ei 'vga|3d|display'
journalctl -k -b | grep -iE 'amdgpu.*(crtc|BAR|error|timeout)'
```

本机实测日志片段：

```
simple-framebuffer simple-framebuffer.0: [drm] fb0: simpledrmdrmfb frame buffer device
Console: switching to colour frame buffer device 180x56
i915 0000:00:02.0: [drm] fb0: i915drmfb frame buffer device
amdgpu 0000:04:00.0: [drm] Initialized amdgpu ...
amdgpu 0000:04:00.0: [drm] Cannot find any crtc or sizes
```

`180x56` 对应内屏 2880x1800。

### ReBAR / Above 4GB 验证（预留）

```bash
lspci -vv -s <eGPU BDF> | grep -iE 'Region|Resizable|BAR'
```

本机 RX 7800 XT（`0000:04:00.0`）实测：

```
Region 0: Memory at 4400000000 (64-bit, prefetchable) [size=16G]
```

- **16G BAR0** → Resizable BAR 生效
- **地址 0x4400000000 > 4GiB** → Above 4GB MMIO 生效

---

## 八、第六步：恢复安全启动（可选）

本机测试环境保持 `Secure Boot disabled`（Setup Mode）。

如果希望恢复 Secure Boot：

1. 确认你的系统引导（GRUB/systemd-boot）和内核已用签名/已正确配置
2. 进入 BIOS `Security → Secure Boot`，按需加载出厂密钥 / 注册密钥后再启用
3. 若以后还要重新进入 SREP 解锁菜单，需要再次关闭 Secure Boot

> SREP 补丁只在本次启动内存中生效；修改并保存的 BIOS 设置不受影响。

---

## 九、注意事项（重点）

### 安全方面

- **确认 BIOS 版本为 `RMAAD4B1P0808`**；`RMAAD4B1P0707`（官网旧包）未实测，切勿当作已验证。
- Secure Boot 必须关闭才能运行 SREP。
- 补丁只改内存，不写 Flash；但写入 BIOS 的选项值会持久化。
- 修改不认识的选项前先记录原值；可随时 `F9` 恢复默认。
- 外接 eGPU 时，先在不插 eGPU 的状态下进 BIOS 改 `Primary Display`，保存后再接 eGPU 测试。
- `Discrete GPU only`、`Discrete Thunderbolt(TM)` 等无对应硬件的项不要开（本机只有一颗 UHD 核显）。
- 不要修改电压/频率/内存时序类高级项。

### 已知现象

- `Boot` 菜单被 `Advanced` 替换（F12 启动菜单仍正常，不影响系统启动）
- `Advanced` 中部分项可能仍然是灰色或隐藏（取决于 `GRAYOUT_IF`/表单条件）
- 固件中存在大量 Intel 参考设置字符串，并不代表该机型实际支持或默认显示
- 本机图形相关实测生效的是 `Primary Display = IGFX`；其余 graphics 选项以实际界面为准

### 操作习惯

- 改完先 `F10` 保存；重启验证失败时进 BIOS `F9` 恢复默认
- 不要在不清楚选项含义时批量改值
- 长按电源键 10 秒可强制关机

---

## 十、故障处理

| 现象 | 可能原因 | 处理 |
|---|---|---|
| U 盘启动项里没有 | 安全启动开启 / 不是 UEFI 项 / 文件不在根目录 | 关闭 Secure Boot，选 `UEFI: <U盘>`，确认根目录有 `EFI/BOOT/BOOTX64.EFI` |
| Shell 提示找不到 SREP | 当前不在 U 盘分区 | `map -r`，切换 `fsN:` 后运行 `SREP.efi` |
| 界面出来了但没有 Advanced | 固件版本不匹配 / 补丁未命中 | 确认 `RMAAD4B1P0808`；观察 SREP 日志是否有匹配/成功信息 |
| Advanced 里找不到 Graphics Configuration | 该项仍被其他条件隐藏 | 先检查 `System Agent (SA) Configuration` / `PCH-IO Configuration`；可在仓库提 issue 附 BIOS 版本与截图 |
| 接 eGPU 后引导画面仍在外接显卡 | `Primary Display` 未保存或未生效 | 拔 eGPU 重进 BIOS 复核 `Primary Display = IGFX`、`Internal Graphics = Enabled`；保存后关机再接 eGPU |
| 改完设置后开不了机界面异常 | 改错了选项 | 开机按 `F2` → `F9` 载入默认 → `F10` 保存；若无法进 BIOS 可长按电源强制关机再试 |

---

## 十一、文件清单

| 文件名 | 大小(字节) | SHA256(前16位) | 说明 |
|---|---:|---|---|
| `EFI/BOOT/BOOTX64.EFI` | 1,163,264 | `4922D9885AC92D8A` | EDK2 UEFI Shell |
| `SREP.efi` | 657,920 | `540ACBBEDA0AA7B4` | SmokelessRuntimeEFIPatcher 0.2.5 |
| `SREP_Config.cfg` | 1,498 | `7D0C4ED6D95F5CC5` | TM2205 / P0808 补丁配置 |
| `startup.nsh` | 22 | `24CAEE64F088038A` | UEFI Shell 自动执行脚本 |
| `RedmiBook_TM2205_BIOS_Unlock.zip` | — | — | 可解压到 U 盘根目录的打包文件 |
| `docs/technical-notes.md` | — | — | 固件分析、字节偏移与验证记录 |

> 仓库**不包含**小米 BIOS 镜像、电脑管家安装包或从官方包中提取的固件内容；
> 本仓库只包含配置、文档与第三方 SREP/Shell 启动文件。

---

## 十二、技术细节

完整分析记录见 [`docs/technical-notes.md`](docs/technical-notes.md)。摘要：

- 目标固件：`RMAAD4B1P0808`（来自 Microsoft Update Catalog `XIAOMI - Firmware - 1.8.1.8`，
  FirmwareId `8956a58d-195f-5f48-9533-19ca67b7379d`，FirmwareVersion `0x70224136`；
  `wucapsule.bin` 内含 `$RMAAD4B1P0808`、`$TM2205`）
- `SetupUtilityApp` 文件 GUID：`3935B0A1-A182-4887-BC56-675528E78877`
- 菜单 GUID 表位于 `SetupUtilityApp` PE body（UEFIExtract 解压后的 `body.bin`）：
  - 数组 A @ `0x24F0`：`Main, Security, Power, Boot, Exit`（实际显示）
  - 数组 B @ `0x2550`：`Main, Advanced, Security, Power, Boot, Exit`
- 64 字节 pattern 唯一出现于 body 偏移 `0x2520`：

```
0983062DAC12AB4596009187513CCDD8266493B604FB7B4AAA51FD49397CDC01000000000000000000000000000000001AB0E0C17E60754BB8BB0631ECFAACF2
```

- 替换：将首 16 字节 `Boot` GUID 替换为 `Advanced` FormSet GUID：
  - `Boot`：`0983062D-AC12-45AB-9600-9187513CCDD8`
  - `Advanced`：`9E76D4C6-487F-2A4D-98E9-87ADCCF35CCC`（`C6D4769E-7F48-4D2A-98E9-87ADCCF35CCC`）
- 补丁后左侧菜单为 `Main, Security, Power, Advanced, Exit`
- `Op SuppressIfPatcher` 扫描 HII 数据库，把 `EFI_IFR_SUPPRESS_IF` 条件改为恒假，释放被压制的选项
- `Op LoadFromFV SetupUtilityApp` 加载模块，`Op Patch` 在内存中替换上述字节

---

## 十三、恢复默认

- BIOS 里按 **`F9`** 载入默认值，再按 **`F10`** 保存，即可恢复出厂设置
- 或重新进 `Advanced` → `System Agent (SA) Configuration` → `Graphics Configuration`，
  把 `Primary Display` 改回 `Auto`

---

## 免责声明

**本仓库内容仅供学习与技术研究使用。修改 BIOS 设置存在风险，请自行承担后果。**

- 作者不对因使用本工具导致的任何设备损坏、数据丢失或保修失效负责
- 补丁仅作用于内存，不修改 Flash，但仍可能因误改 BIOS 选项导致无法开机或显示异常
- **请务必确认机型与 BIOS 版本匹配后再使用**
- 操作前建议记录原始设置值，以便恢复

---

## 致谢与许可

本仓库的配置文件与文档为原创，采用 [MIT License](LICENSE)。

其中包含的第三方二进制文件遵循各自许可：

| 组件 | 来源 | 许可 |
|---|---|---|
| `EFI/BOOT/BOOTX64.EFI` | [EDK2 UEFI Shell](https://github.com/tianocore/edk2) | BSD-2-Clause-Patent |
| `SREP.efi` | [Maxinator500/SmokelessRuntimeEFIPatcher-RUS](https://github.com/Maxinator500/SmokelessRuntimeEFIPatcher-RUS)（原作者 SmokelessCPUv2） | 上游未声明明确许可证 |

> SREP 原始仓库已被删除，本仓库使用的是社区维护的备份分支。
> 若原作者要求，将移除相关二进制文件。

感谢：

- [rzcdz](https://github.com/rzcdz/redmibook-tm2309-bios-unlock) — 参考项目 `redmibook-tm2309-bios-unlock`，本配置与文档沿用其思路与结构
- [SmokelessCPUv2](https://github.com/SmokelessCPUv2) — 开发 SREP
- [Maxinator500](https://github.com/Maxinator500) — 维护 SREP 备份分支并提供 `SuppressIfPatcher`
- [TianoCore / EDK2](https://github.com/tianocore/edk2) — UEFI Shell

---

## 相关项目

- [rzcdz/redmibook-tm2309-bios-unlock](https://github.com/rzcdz/redmibook-tm2309-bios-unlock)
  —— RedmiBook Pro 16 2024（TM2309）的 SREP 解锁参考实现
- [Maxinator500/SREP-Patches](https://github.com/Maxinator500/SREP-Patches)
  —— SREP 补丁清单
- [LongSoft/UEFITool](https://github.com/LongSoft/UEFITool)
  —— 固件解析/提取工具
- [Oksion/XiControl](https://github.com/Oksion/XiControl)
  —— 小米驱动/BIOS OTA 协议参考实现
