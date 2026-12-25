# Audi MHI2 原生无线 CarPlay 技术实现 Wiki

[English](Home-EN) | **简体中文**

> [!WARNING]
> **免费开源防坑与自担风险声明**
>
> 本项目基于 **GNU GPLv3** 免费开源，官方从未授权任何个人或商家收费售卖（请勿花钱购买），按“原样（AS IS）”提供，仅供车载系统与无线 CarPlay 协议研究交流。对车机系统进行任何修改、刷写、安装或卸载操作均存在固有风险（包括但不限于系统异常、功能失效、数据丢失或主机故障）。**作者（`@emotional-lau`）不对任何因参考、使用、安装、刷写或卸载本项目内容所产生的直接或间接风险与损失承担任何责任。一旦您决定进行任何刷写或安装操作，即视为您已充分知晓并同意自行承担全部风险；操作前请务必通过 M.I.B. 完成原厂完整备份。**

---

本 Wiki 系统梳理奥迪经典 **Harman MHI2（NVIDIA Tegra，QNX 6.5 ARM32）** 车机平台上原生无线 Apple CarPlay 的完整技术实现路径——在不改动系统底软、不替换原厂网卡驱动的前提下，复用车载蓝牙、车载 Wi‑Fi 热点（`uap0`）与原厂 `libairplay.so (210.81)`，实现脱卡冷启动开机自启、Virtual Cockpit 仪表无线全套件适配，以及按 SHA-1 逐字节还原原厂核心程序并清理全部自有文件与菜单项，同时完整保留原厂有线 USB CarPlay 与蓝牙通话/音频通路。

> [!IMPORTANT]
> **当前发布状态：正式版 [`v1.0.0`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v1.0.0) 现已发布（CN 国行多固件首发）**
>
> - **本版正式支持固件**：国行 **`MHI2_CN_AU37x_P0916`（MU0916）**（含离线逐字节同源白名单 **`MHI2_CN_AU37x_P1003`**）与国行 **`MHI2_CN_AUG22_K0730`（MU0729 / `052PROD`）**，GPLv3 完整源码亦已同步公开。
> - **后续版本规划**：EU 欧版固件（`MHI2_ER_AU57x_K3663`、`MHI2_ER_AUG22_K3344 / K3346`，当前实验测试中）与国行 `AU57x K1006_2` 测试版**待社区实车测试结束后将在后续正式版本中加入**；**单一包多固件支持**也将随后续版本**视实际情况而定**评估加入。欢迎社区开发者 Fork 或提交 PR！
> - 安装包坚持**零原厂二进制分发**原则，通过在车机本地校验原厂文件 SHA-1 后现场合成目标补丁的方式确保版权合规与跨固件防呆。

---

## 一、实车里程碑时间线

| 时间节点 | 实车验证里程碑 |
| :--- | :--- |
| **2026-11-16** | 项目立项，完成目标固件只读结构分析与基线测绘 |
| **2026-11-19 ~ 11-22** | 打通蓝牙 iAP2 与 MFi 鉴权、车载 Wi‑Fi 凭据无线交接、HAP 配对加密，以及 `800×480` H.264 主屏点亮与 MMI 旋钮交互 |
| **2026-11-23 ~ 11-25** | 实现全路无线音频零卡顿（48 kHz AAC-LC 音乐 + 16 kHz Opus 导航提示/双向通话/Siri）、零 Flash 配对持久化、经典蓝牙优雅释放，以及车载热点无 SIM 卡弹窗抑制 |
| **2026-11-26 ~ 11-27** | 打通 Audi Virtual Cockpit 仪表全屏地图投屏兼容，并通过 33.7 分钟高并发零崩溃实车验证 |
| **2026-12-01 ~ 12-02** | 完成 Virtual Cockpit 仪表全功能无线适配：音频曲目与 1 Hz 平滑进度、手机信号格、专辑封面、3D 转向箭头卡片（RGI）、通话列表/弹窗/双向控话，以及全球动态时区与夏令时自动同步 |
| **2026-12-06** | **整体核心功能与日常脱卡形态完成实车验收**：脱卡冷启动开机自启、GEM 绿菜单独立控制页、按 SHA-1 逐字节还原原厂程序，以及 45 分钟连续行驶零欠载测试通过 |
| **2026-12-07** | **去单车硬编码与多设备蓝牙通用化完成实车验收**：实现运行时动态读取热点凭据与 AP 状态、本机蓝牙地址与配件身份、自适应空闲 Wi‑Fi Vendor IE 槽位、多台 iPhone 调度与对端设备名清洗；随后完成单次 **3 小时 23 分**高负载长测零掉线 |
| **2026-12-13 ~ 12-14** | **深度休眠与长稳收口**：蓝牙停机异步生命周期与严格对齐加固通过多轮整夜休眠冷启及 45 分钟行车回归（零新增蓝牙停机核心转储）；接收端 `512 KiB` 日志轮转与 60 秒高频请求汇总实车验收通过（日志降噪约 **85%**、`/ramdisk ~2%`） |
| **2026-12-15** | **核心功能与交互边界实车全线收官**：MMI 真实 UTF-8 设备名称显示（`<设备名> (WiFi)`，冷启首次插入直达）、主动/被动断连状态边界（MMI 取消不抢连、重选秒连、被动断连自恢复）与 **USB 有线 CarPlay 优先避让**（插线无复位让位、拔线自动恢复）均完成实车验收（`/ramdisk ~2%`、零新增核心转储、稳态零欠载） |
| **2026-12-16** | **零原厂二进制现场补丁安装器、`FAAD2` GPLv3 开源与 `v0.1.0-beta.1` 发布**：完成 `FAAD2 2.11.4`（纯 C 定点 AAC-LC）替换、独立 MFi 组件与车机端差分现场补丁引擎的原地升级、USB 有线切换、按 SHA-1 还原三份原厂程序并移除自有文件与 GEM 菜单、纯原厂初装与拔卡冷启直连、48 kHz AAC 零欠载播放与 `certprep.log` 导出全闭环实测（`/ramdisk ~2%`、零新增核心转储）；完成 GPLv3 源码公开、五门禁封包检验（发布包 `427,035 B`，零原厂二进制）并发布首个 Pre-release **`v0.1.0-beta.1`**（因全新安装缺失 `tr` 导致无法生成配对 ID 已暂停下载，请直接使用 `v0.1.0-beta.2`） |
| **2026-12-21** | **`v0.1.0-beta.2` 实车全线验收与发布**：原生 `wcp_wifi_cfg --gen-uuid` 彻底移除 `tr` 依赖并自动清理 `beta.1` 遗留孤儿 `identity.v1`（针对 Issue #11）；修复并发 `AirPlayReceiverSessionTearDown` 竞态死锁（`TIMEOUT_SHUTDOWN`）与 `mdnsd` 退出后 `-65563` 无效重拨熔断，补充断开诊断埋点与音频中继极端 OOM 2-FD 回收；开放离线逐字节同源的国行 `MHI2_CN_AU37x_P1003`（MU0916）安装器白名单、对齐 GEM `disable.sh` 文案并验证兼容 `chefranov` 至 `v1.1.17`；完成原地升级、`Clear Pair` 全新配对、冷启直连、USB 切换与全路音频零欠载实车验收并通过五门禁封包发布（`428,945 B`，零原厂二进制） |
| **2026-12-23 ~ 12-25** | **正式版 [`v1.0.0`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v1.0.0) 实车验收与 CN 多固件首发**：修复 `btstack` `EVM_Process` 优先级 1 `MoveList` 竞态崩溃（`priority = 1 -> 2`）；正式合入实车点亮验收通过的国行 `MHI2_CN_AUG22_K0730 (052PROD)` 多固件 Profile 与 `uap_bss_started` 优先热点冷启恢复逻辑；用户可见路径与菜单统一更名为 **`MHI2 Wireless CarPlay` / `mhi2_wcp` / `=>MHI2_WCP<=`** 并实车通过老版无损原地迁移；新增按需增量抓 core（`MHI2_WCP_GRAB_CORES.TXT`）、第三方 VC 补丁 `hooks.d/` 开放接口及 GEM 绿菜单开源防骗声明；同步产出两份五门禁正式安装包并开启 EU / C7.5 社区实验测试 |

---

## 二、Wiki 导航地图

### 1. 概览与兼容范围（现已开放）

| 页面 | 内容说明 |
| :--- | :--- |
| [首页（Home）](Home) | 项目定位、Release 状态说明与实车里程碑时间线 |
| [固件兼容与前置条件](Compatibility) | 正式支持固件（`P0916`/`P1003`、`K0730 052PROD`）、实验测试与 EU 规划、排除平台说明及 `chefranov/mhi2-au37x-carplay` 共存要求 |

### 2. 技术实现原理（现已开放）

| 页面 | 内容说明 |
| :--- | :--- |
| [总体架构与模块分工](Architecture-Overview) | 端到端数据/控制流图、原厂子系统复用边界及六大模块职责划分 |
| [蓝牙多机发现与 Wi‑Fi 交接](Bluetooth-and-WiFi-Handover) | 多台 iPhone 蓝牙调度与安全门控、原厂 MFi 离线签名、运行时动态凭据与空闲 Vendor IE 槽位管理、低干扰网络守护 |
| [AirPlay 运行时与全路音频](AirPlay-and-Audio) | 原厂 `libairplay.so (210.81)` 无线 HAP 扩展、`LD_PRELOAD` 链式托管、无 SIM 弹窗抑制与分离式无线音频中继 |
| [Virtual Cockpit 仪表无线适配](Virtual-Cockpit-Integration) | 仪表副屏地图回环转换，以及复用标准控制通道无线 iAP2 桥接驱动曲目/1 Hz 进度/封面/信号格/RGI 箭头/双向电话与动态时区的实现方式 |
| [脱卡自启与原厂还原架构](Auto-Start-and-Clean-Restore) | 三业务薄包装与防砖护栏、只读载荷与持久配对分离存储、GEM 绿菜单独立控制页及 SHA-1 逐字节原厂程序还原与自有文件清理机制 |
| [第三方 VC 补丁对接约定（hooks.d）](Third-Party-VC-Hooks) | 第三方 Virtual Cockpit 仪表补丁的四层对接契约与 `/mnt/ota/mhi2_wcp/hooks.d/*.sh` 生命周期钩子规范 |

### 3. 安装与使用手册（现已正式开放）

| 页面 | 内容说明 |
| :--- | :--- |
| [安装与原厂还原](Installation-and-Uninstall) | `v1.0.0` 下载校验、M.I.B. / SSH 安装与旧版无损升级迁移、应急旁路、`RESTORE` 原厂还原与 `DUMP` 导出全流程 |
| [GEM 绿菜单控制页](GEM-Control-Menu) | 拔卡绿菜单 `=>MHI2_WCP<=` 五项按钮操作说明、按需抓 core 与状态解读 |
| [常见问题 FAQ](FAQ) | 多固件支持范围、有线/仪表共存、GPLv3 合规声明与高频排障问答 |

---

## 三、参考项目与致谢

本项目在前期协议规范分析与系统架构调研过程中主要参考了以下 6 个开源社区项目：

1. **[joeyQuery/MHI2-wirelessCarPlay](https://github.com/joeyQuery/MHI2-wirelessCarPlay)** — 经典 MHI2 平台的蓝牙 iAP2 / DIO / AirPlay 边界追踪分析与固件对照研究记录。
2. **[korhojoa/mib2-extenders](https://github.com/korhojoa/mib2-extenders)** — MIB2 High（QNX）平台蓝牙服务生命周期管理、Wi‑Fi 热点接入与系统扩展架构实践。
3. **[luka-dev/mib2q-carplay-rgi](https://github.com/luka-dev/mib2q-carplay-rgi)** — 无线 CarPlay 完整协议阶段设计、Bonjour 控制发现与连接触发、系统集成管理器架构、原厂 AirPlay `210.81` 交互边界，以及 GEM 绿菜单独立控制页与清单化无痕卸载思路。
4. **[congobg/MHI2Q_WiFi_CarPlay](https://github.com/congobg/MHI2Q_WiFi_CarPlay)** — 基于原厂 `libairplay.so (210.81)` 的无线音频中继思路、音频格式能力声明、麦克风上行方案，以及启动模式旁路与应急禁用防砖护栏思路。
5. **[chefranov/mhi2-au37x-carplay](https://github.com/chefranov/mhi2-au37x-carplay)** — 面向奥迪 MHI2 AU37x 虚拟座舱的仪表 CarPlay 副屏投屏与扩展项目，本方案已与其 `v1.1.15 ~ v1.1.17` 实现链式共存及全部仪表扩展功能的无线化打通。
6. **[Mr-MIBonk/M.I.B._More-Incredible-Bash](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash)** — MIB2 社区维护与绿菜单自定义脚本安装生态基础。

同时特别致谢 **Antigravity（AI 协作伙伴）**：在本项目的协议研究、QNX/ARM32 离线构建与仿真测试设计、音频与协议架构打磨，以及文档梳理维护全过程中提供持续深度的技术协作。

> [!NOTE]
> 以上参考均仅限公开协议规范与工程架构思路调研；本项目全部第一方代码均为洁净室（clean-room）独立原创实现，仅集成合规的第三方开源音频编解码器 `FAAD2`（GPL-2.0-or-later）与 `libopus`（BSD-3-Clause），并以 **GNU GPLv3** 免费开源（详见主仓库 `LICENSE` 与 `THIRD_PARTY_NOTICES.txt`）。官方从未授权任何收费售卖或代刷服务，任何二次分发须严格遵守 GPLv3。
