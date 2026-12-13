# Audi MHI2 CN P0916 原生无线 CarPlay 技术实现 Wiki

[English](Home-EN) | **简体中文**

> [!WARNING]
> **免责与自担风险声明**
>
> 本项目及文档仅用于技术研究与个人非商业学习交流。对车机系统进行任何修改、刷写、安装或卸载操作均存在固有风险（包括但不限于系统异常、功能失效、数据丢失或主机故障）。**作者（`@emotional-lau`）不对任何因参考、使用、安装、刷写或卸载本项目内容所产生的直接或间接风险与损失承担任何责任。一旦您决定进行任何刷写或安装操作，即视为您已充分知晓并同意自行承担全部风险；操作前请务必通过 M.I.B. 完成原厂完整备份。**

---

本 Wiki 系统梳理奥迪经典 **MHI2（`MHI2_CN_AU37x_P0916` / MU0916，NVIDIA Tegra，QNX 6.5 ARM32）** 车机平台上原生无线 Apple CarPlay 的完整技术实现路径——在不改动系统底软、不替换原厂网卡驱动的前提下，复用车载蓝牙、车载 Wi‑Fi 热点（`uap0`）与原厂 `libairplay.so (210.81)`，实现脱卡冷启动开机自启、Virtual Cockpit 仪表无线全套件适配，以及 100% 逐字节可逆的无痕卸载，同时完整保留原厂有线 USB CarPlay 与蓝牙通话/音频通路。

> [!IMPORTANT]
> **当前发布状态与整体测试时间说明**
>
> - 本项目已于 **2026 年 12 月 6–7 日**完成整体功能、脱卡冷启动自启、Virtual Cockpit 仪表全套件与多设备通用化的完整实车测试（随后并完成 **3 小时 23 分**连续高负载长测，全程零掉线）。
> - **目前 Release 仍在进一步调试与稳定性完善中，暂未发布。**
> - **当前 Release 仅适配国行 `MHI2_CN_AU37x_P0916`，其余固件适配计划未定（无 ETA）。**
> - 未来发布的安装包将坚持**零原厂二进制分发**原则，通过在车机本地校验原厂文件 SHA-1 后现场合成目标补丁的方式确保版权合规与跨固件防呆。

---

## 一、实车里程碑时间线

| 时间节点 | 实车验证里程碑 |
| :--- | :--- |
| **2026-11-16** | 项目立项，完成目标固件只读结构分析与基线测绘 |
| **2026-11-19 ~ 11-22** | 打通蓝牙 iAP2 与 MFi 鉴权、车载 Wi‑Fi 凭据无线交接、HAP 配对加密，以及 `800×480` H.264 主屏点亮与 MMI 旋钮交互 |
| **2026-11-23 ~ 11-25** | 实现全路无线音频零卡顿（48 kHz AAC-LC 音乐 + 16 kHz Opus 导航提示/双向通话/Siri）、零 Flash 配对持久化、经典蓝牙优雅释放，以及车载热点无 SIM 卡弹窗抑制 |
| **2026-11-26 ~ 11-27** | 打通 Audi Virtual Cockpit 仪表全屏地图投屏兼容，并通过 33.7 分钟高并发零崩溃实车验证 |
| **2026-12-01 ~ 12-02** | 完成 Virtual Cockpit 仪表全功能无线适配：音频曲目与 1 Hz 平滑进度、手机信号格、专辑封面、3D 转向箭头卡片（RGI）、通话列表/弹窗/双向控话，以及全球动态时区与夏令时自动同步 |
| **2026-12-06** | **整体核心功能与日常脱卡形态完成实车验收**：脱卡冷启动开机自启、GEM 绿菜单独立控制页、按 SHA-1 100% 逐字节无痕卸载，以及 45 分钟连续行驶零欠载测试通过 |
| **2026-12-07** | **去单车硬编码与多设备蓝牙通用化完成实车验收**：实现运行时动态读取热点凭据与 AP 状态、本机蓝牙地址与配件身份、自适应空闲 Wi‑Fi Vendor IE 槽位、多台 iPhone 调度与对端设备名清洗；随后完成单次 **3 小时 23 分**高负载长测零掉线 |

---

## 二、Wiki 导航地图

### 1. 概览与兼容范围（现已开放）

| 页面 | 内容说明 |
| :--- | :--- |
| [首页（Home）](Home) | 项目定位、Release 状态说明与实车里程碑时间线 |
| [固件兼容与前置条件](Compatibility) | `MHI2_CN_AU37x_P0916` 硬件/软件前提、排除平台说明及 `chefranov/mhi2-au37x-carplay` 共存要求 |

### 2. 技术实现原理（现已开放）

| 页面 | 内容说明 |
| :--- | :--- |
| [总体架构与模块分工](Architecture-Overview) | 端到端数据/控制流图、原厂子系统复用边界及六大模块职责划分 |
| [蓝牙多机发现与 Wi‑Fi 交接](Bluetooth-and-WiFi-Handover) | 多台 iPhone 蓝牙调度与安全门控、原厂 MFi 离线签名、运行时动态凭据与空闲 Vendor IE 槽位管理、低干扰网络守护 |
| [AirPlay 运行时与全路音频](AirPlay-and-Audio) | 原厂 `libairplay.so (210.81)` 无线 HAP 扩展、`LD_PRELOAD` 链式托管、无 SIM 弹窗抑制与分离式无线音频中继 |
| [Virtual Cockpit 仪表无线适配](Virtual-Cockpit-Integration) | 仪表副屏地图回环转换，以及复用标准控制通道无线 iAP2 桥接驱动曲目/1 Hz 进度/封面/信号格/RGI 箭头/双向电话与动态时区的实现方式 |
| [脱卡自启与无痕还原架构](Auto-Start-and-Clean-Restore) | 三业务薄包装与防砖护栏、只读载荷与持久配对分离存储、GEM 绿菜单独立控制页及 SHA-1 逐字节无痕卸载机制 |

### 3. 安装与使用手册（预留骨架，待 Release 完善后接入）

| 页面 | 当前状态 |
| :--- | :--- |
| [安装与无痕卸载](Installation-and-Uninstall) | ⏳ 占位中 —— Release 调试完成后补齐详细操作步骤 |
| [GEM 绿菜单控制页](GEM-Control-Menu) | ⏳ 占位中 —— 已完成实现并列出 4 项控制功能概览 |
| [常见问题 FAQ](FAQ) | ⏳ 占位中 —— 已梳理适配范围、共存与安全性高频问答 |

---

## 三、参考项目与致谢

本项目在前期协议规范分析与系统架构调研过程中主要参考了以下 6 个开源社区项目：

1. **[joeyQuery/MHI2-wirelessCarPlay](https://github.com/joeyQuery/MHI2-wirelessCarPlay)** — 经典 MHI2 平台的蓝牙 iAP2 / DIO / AirPlay 边界追踪分析与固件对照研究记录。
2. **[korhojoa/mib2-extenders](https://github.com/korhojoa/mib2-extenders)** — MIB2 High（QNX）平台蓝牙服务生命周期管理、Wi‑Fi 热点接入与系统扩展架构实践。
3. **[luka-dev/mib2q-carplay-rgi](https://github.com/luka-dev/mib2q-carplay-rgi)** — 无线 CarPlay 完整协议阶段设计、Bonjour 控制发现与连接触发、系统集成管理器架构、原厂 AirPlay `210.81` 交互边界，以及 GEM 绿菜单独立控制页与清单化无痕卸载思路。
4. **[congobg/MHI2Q_WiFi_CarPlay](https://github.com/congobg/MHI2Q_WiFi_CarPlay)** — 基于原厂 `libairplay.so (210.81)` 的无线音频中继思路、音频格式能力声明、麦克风上行方案，以及启动模式旁路与应急禁用防砖护栏思路。
5. **[chefranov/mhi2-au37x-carplay](https://github.com/chefranov/mhi2-au37x-carplay)** — 面向奥迪 MHI2 AU37x 虚拟座舱的仪表 CarPlay 副屏投屏与扩展项目，本方案已与其 `v1.1.15+` 实现链式共存及全部仪表扩展功能的无线化打通。
6. **[Mr-MIBonk/M.I.B._More-Incredible-Bash](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash)** — MIB2 社区维护与绿菜单自定义脚本安装生态基础。

同时特别致谢 **Antigravity（AI 协作伙伴）**：在本项目的协议研究、QNX/ARM32 离线构建与仿真测试设计、音频与协议架构打磨，以及文档梳理维护全过程中提供持续深度的技术协作。

> [!NOTE]
> 以上参考均仅限公开协议规范与工程架构思路调研；本项目全部代码均为独立原创实现（Clean-room），未复制或直接引用任何第三方 GPLv3 源码。版权归作者（**GitHub: `@emotional-lau` / 微博・汽车之家: `@emotional_lau`**）所有，严禁任何未经授权的商业化与倒卖行为。
