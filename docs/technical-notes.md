# TM2205 / RMAAD4B1P0808 技术分析记录

本文记录针对 Redmi Book 14（主板 `TM2205`）BIOS `RMAAD4B1P0808` 的 SREP 配置
（`SREP_Config.cfg`）的分析、验证过程与已知限制。

> 仓库不包含任何小米固件/WU 胶囊/电脑管家内容；分析所用固件由用户从官方公开下发渠道
> 获取并本地分析，仅在此记录结论。

---

## 1. 测试机与固件

| 项目 | 值 |
|---|---|
| DMI product | `Redmi Book 14` |
| DMI board | `TM2205` |
| BIOS | `RMAAD4B1P0808` |
| BIOS date | `09/12/2024` |
| BIOS 镜像内版本串 | `$RMAAD4B1P0808` / `$TM2205` |
| CPU | `i5-12450H`（8C/12T，VMX） |
| iGPU | `8086:46a3` Intel UHD Graphics |
| eGPU 测试卡 | `1002:747e` AMD Navi 32 [RX 7700 XT / 7800 XT]，OCuLink |

### 固件来源线索

- 小米官网服务页（`mi.com/service/notebook/drivers/M59`）只提供旧版 `RMAAD4B1P0707`。
- 小米电脑管家 whippet OTA（`checkUpdate`，product `TM2205`/`M59`，category `bios`）
  返回 `modules: []`，说明该机型没有 OTA BIOS 包。
- 当前 P0808 来自 **Microsoft Update Catalog**：
  - 包名：`XIAOMI - Firmware - 1.8.1.8`（2024-09-11 上架）
  - `wufu.inf`：`DriverVer = 09/12/2024,1.8.1.8`
  - `FirmwareId = {8956a58d-195f-5f48-9533-19ca67b7379d}`（与 fwupd ESRT 匹配）
  - `FirmwareVersion = 0x70224136`（`1881293110`）
  - 胶囊内包含 `$RMAAD4B1P0808`、`$TM2205`、`TM2205R1.fd`
- Update Catalog 搜索 `xiaomi Firmware` 的全部 76 条结果中，匹配该 GUID 的只有 3 个版本：
  - `1.6.1.6` / 06/19/2023 / `0x70224134` / P0606
  - `1.7.1.7` / 01/24/2024 / `0x70224135` / P0707
  - `1.8.1.8` / 09/12/2024 / `0x70224136` / P0808（当前版本即最新，无更高版本）
  - 2025/2026 的新条目 GUID 均属于其他机型。

---

## 2. 固件解析

使用工具：

- UEFITool `UEFIExtract 0.42.0`（LongSoft）
- IFRExtractor-RS 1.7.0（本模块的 HII 表单不是标准 FFS HII 包格式，未直接解析成功，仅用 UEFIExtract 的模块/字符串结果）

对 P0808 的 `wucapsule.bin` 执行 UEFIExtract 后：

- 模块目录：`.../123 SetupUtilityApp`（File GUID `3935B0A1-A182-4887-BC56-675528E78877`）
- 文件：`0 PE32 image section/body.bin`（10,816 字节）
- 菜单 GUID 表（PE body 内，解压后的偏移）：

| 数组 | 起始偏移 | 内容 |
|---|---|---|
| A（实际菜单） | `0x24F0` | `Main, Security, Power, Boot, Exit`，之后 16 字节零 |
| B（隐藏菜单） | `0x2550` | `Main, Advanced, Security, Power, Boot, Exit`，之后 16 字节零 |

各 GUID：

| 名称 | GUID |
|---|---|
| Main | `1AB0E0C1-607E-4B75-B8BB-0631ECFAACF2` |
| Security | `64F70452-DF25-48A2-B337-9EC122B85E0D` |
| Power | `FE9786EE-904C-40D6-A4D2-CC0762DDFC76` |
| Boot | `0983062D-AC12-45AB-9600-9187513CCDD8` |
| Exit | `266493B6-FB04-4A7B-AA51-FD49397CDC01` |
| Advanced | `9E76D4C6-487F-2A4D-98E9-87ADCCF35CCC`（`C6D4769E-7F48-4D2A-98E9-87ADCCF35CCC`） |

> Advanced FormSet GUID 亦存在于 `SetupUtility` 模块（偏移 `1453098`，UTF-16 字符串之外的表单数据区域）。

### 64 字节 pattern

`SREP_Config.cfg` 中 Pattern：

```
0983062DAC12AB4596009187513CCDD8266493B604FB7B4AAA51FD49397CDC01000000000000000000000000000000001AB0E0C17E60754BB8BB0631ECFAACF2
```

对应字节布局：

```
[0x2520] Boot   (16B)
[0x2530] Exit   (16B)
[0x2540] 0      (16B, 数组 A 结束)
[0x2550] Main   (16B, 数组 B 开始)
```

- 该 64 字节序列在 `SetupUtilityApp` PE body 中**恰好出现 1 次**（偏移 `0x2520`）。
- Replacement 与 Pattern 等长，只改前 16 字节为 Advanced GUID：

```
9E76D4C6487F2A4D98E987ADCCF35CCC266493B604FB7B4AAA51FD49397CDC01000000000000000000000000000000001AB0E0C17E60754BB8BB0631ECFAACF2
```

- 替换后：数组 A 变成 `Main, Security, Power, Advanced, Exit`（Boot 项被 Advanced 替换），
  数组 B 保持不变。
- 与参考项目 `rzcdz/redmibook-tm2309-bios-unlock` 的 Pattern 字节完全一致（两机
  `SetupUtilityApp` 的菜单 GUID 表相同），但本机的表位于 `0x2520`（参考机为 `0x25B0` 附近）。

### SREP 配置逻辑

`SREP_Config.cfg`：

```
Op SuppressIfPatcher

Op LoadFromFV
SetupUtilityApp

Op Patch
Pattern
<pattern>
<replacement>

Op Exec
```

1. `Op SuppressIfPatcher`：扫描 HII 数据库，把 `EFI_IFR_SUPPRESS_IF` 条件改为恒假；
2. `Op LoadFromFV SetupUtilityApp`：加载 `SetupUtilityApp` 模块；
3. `Op Patch`：在内存中把 `Boot` 菜单 GUID 替换为 `Advanced` FormSet GUID；
4. `Op Exec`：执行。

补丁只在内存中生效；重启后恢复原样。通过 BIOS 设置界面修改并保存的值则写入 NVRAM，
重启后依然有效。

---

## 3. 固件中确认存在的图形相关字符串

从 P0808 的 `SetupUtility` 模块（`254 SetupUtility/2 PE32 image section/body.bin`）
UTF-16 字符串中确认存在以下条目（仅证明表单字符串存在，不代表全部实际显示）：

- `Graphics Configuration`
- `Display Configuration`
- `Primary Display`
- `Internal Graphics`
- `DVMT Pre-Allocated`
- `Above 4GB MMIO BIOS assignment`
- `PCIE Resizable BAR Support`
- `Enable Display Audio Link in Pre-OS`
- `Dual Vga Controllers Support`
- `Discrete GPU only`（本机无独显，硬件不适用）
- `Discrete Thunderbolt(TM)` 系列（本机无 Thunderbolt eGPU 通路，硬件不适用）

本机实测通过本配置进入 `Advanced` 后将 `Primary Display` 改为 `IGFX` 并保存，
解决了 OCuLink RX 7800 XT 接入时 POST/BIOS/GRUB 被送到外接显卡的问题。

---

## 4. 实机验证记录（Linux）

接入 RX 7800 XT（OCuLink，PCI 路径 `0000:00:06.2` → `02:00.0` → `03:00.0` → `04:00.0`）
后重启：

### 引导视频路径

```
simple-framebuffer simple-framebuffer.0: [drm] fb0: simpledrmdrmfb frame buffer device
Console: switching to colour frame buffer device 180x56
i915 0000:00:02.0: [drm] fb0: i915drmfb frame buffer device
amdgpu 0000:04:00.0: [drm] Cannot find any crtc or sizes
```

- `180x56` 字符控制台 = 2880x1800 内屏（eDP）
- `card1-eDP-1`（iGPU）：`connected` / `enabled`
- eGPU 为 `card0` / `renderD129`，未接管 framebuffer
- 结论：`Primary Display=IGFX` 生效，引导画面留在内屏

### ReBAR / Above 4GB

```
04:00.0 VGA ... [1002:747e]
Region 0: Memory at 4400000000 (64-bit, prefetchable) [size=16G]
Region 2: Memory at 43ffe00000 (64-bit, prefetchable) [size=2M]
```

- 16G BAR0 → Resizable BAR 已启用
- BAR 位于 4GiB 以上 → Above 4GB MMIO 分配生效

### 其他状态（Linux 下检查）

- `vmx` 存在，lscpu 显示 VT-x；8 核 12 线程 → Hyper-Threading 开启
- `/sys/class/tpm/tpm0`，`tpm_version_major=2` → TPM 2.0 (PTT) 开启
- `SecureBoot disabled`，`SetupMode=1`（SREP 运行前提）
- ACPI `DMAR` 表存在（固件 VT-d 暴露）；`/sys/kernel/iommu_groups` 为空，
  若需 VFIO 需在 kernel cmdline 启用 `intel_iommu=on`（不是 BIOS 设置问题）
- 内核日志无 AER / link down / amdgpu timeout

---

## 5. 已知限制 / 未验证项

- 仅静态验证 + 上述实机验证；未测试其他 BIOS 版本（如 P0707）。
- 未逐项验证 `Above 4GB` / `ReBAR` 修改前后差异（本机默认已启用）。
- `Advanced` 中各 Intel 参考选项是否出现受 `GRAYOUT_IF`/表单条件影响；
  `Op SuppressIfPatcher` 只处理 `SUPPRESS_IF`，不处理 `GRAYOUT_IF`。
- 未解析出 Setup/PchSetup 等变量中各选项的字节偏移；本仓库不提供基于 NVRAM 偏移的修改方式。
- 外接显卡场景下仍需正确设置 BIOS `Primary Display`；若固件/驱动更新后失效，需重新验证。
