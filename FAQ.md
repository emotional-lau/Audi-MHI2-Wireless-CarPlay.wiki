# 常见问题 FAQ

[English](FAQ-EN) | **简体中文**

> [!WARNING]
> **免费开源防坑与自担风险声明**
>
> - **本项目基于 GNU GPLv3 免费开源，官方从未授权任何个人或商家收费售卖刷机包、卡包或代刷服务 —— 请勿花钱购买（Free & Open Source — Do not pay for this）！**
> - 本项目及文档按“原样（AS IS）”提供，仅供车载电子系统、QNX 架构及无线 CarPlay 协议研究交流。对车机系统进行任何修改、刷写、安装或卸载操作均存在固有风险（包括但不限于系统异常、功能失效、数据丢失或主机故障）。**作者（`@emotional-lau`）不对任何因参考、使用、安装、刷写或卸载本项目内容所产生的直接或间接风险与损失承担任何责任。一旦您决定进行任何刷写或安装操作，即视为您已充分知晓并同意自行承担全部风险；操作前请务必通过 M.I.B. 完成原厂完整备份。**

---

> [!IMPORTANT]
> **当前发布状态：正式版 `v1.0.0`（CN 国行多固件首发）现已发布**
>
> - 完整 GPLv3 源码与正式版 **`v1.0.0`** 现已发布：支持国行 **`MHI2_CN_AU37x_P0916`（MU0916）**（含同源白名单 **`MHI2_CN_AU37x_P1003`**）与国行 **`MHI2_CN_AUG22_K0730`（MU0729 / `052PROD`）**；EU 欧版固件与单一包多固件支持待测试结束后在后续正式版视情况加入。

---

### 1. `v1.0.0` 已包含哪些实车能力？目前有哪些已知低危项？
- **已实车闭环验证的能力**：`btstack` `EVM_Process` 优先级竞态修复（`priority = 1 -> 2`）、统一 `mhi2_wcp` / `=>MHI2_WCP<=` 路径与老版无损原地迁移、`uap_bss_started` 优先热点冷启恢复、按需增量抓 core（`MHI2_WCP_GRAB_CORES.TXT`）、第三方 VC 补丁 `hooks.d/` 开放接口、GEM 绿菜单开源防骗声明；脱卡冷启动开机自启（`/ramdisk ~2%`）、原生 `wcp_wifi_cfg --gen-uuid` 全新配对、并发 `TearDown` 串行化与 `-65563` 熔断、多台 iPhone 调度与真实 UTF-8 设备名、主动/被动断连分离、USB 有线 CarPlay 自动无复位避让、48 kHz AAC-LC（`FAAD2 2.11.4`）+ 16 kHz Opus 全路零欠载音频、Virtual Cockpit 仪表全套件（搭配 `chefranov v1.1.15 ~ v1.1.17`）、无 SIM 卡弹窗抑制，以及零原厂二进制的现场差分安装与按 SHA-1 还原闭环。
- **已知低危项**：
  1. 部分第三方音乐 App（如网易云音乐）在少数曲目的分包更新路径下，偶发仪表曲目总时长归零；Apple Music 等标准曲目显示正常，不影响音频播放与后续切歌。
  2. 原地升级、切换有线或长时间驻留后如遇偶发首次连接中断，通常会在下一次重拨后自恢复。

### 2. 支持我的车机固件吗？（例如 `P1003`、`K0730`、`K1006_2`、`MHI2_ER_*`、`MHI2Q_*`、`MST2_*`）
- **正式版 `v1.0.0` 支持**：国行 **`MHI2_CN_AU37x_P0916` / 同源 `P1003`（MU0916）** 与国行 **`MHI2_CN_AUG22_K0730`（MU0729 / `052PROD`，不含 `053PROD`）**，各配独立五门禁安装包。
- **社区实验测试中（后续正式版加入）**：国行 `MHI2_CN_AU57x_K1006_2`（MU1005）、欧版 `MHI2_ER_AU57x_K3663`（MU1425）与 `MHI2_ER_AUG22_K3344 / K3346`（MU1438）均已发布独立实验 Pre-release，待测试结束后合入后续正式版；单一包多固件支持亦将视实际情况评估加入。
- 高通 `MHI2Q_*`、`MHIG_*`、`MST2_*` 与 `MH2P_*` 硬件/系统架构完全不同，**不在本项目支持范围内**。

### 3. 安装后原厂有线 USB CarPlay 和原厂蓝牙还能正常使用吗？
可以 100% 保留。无线会话以独立虚拟设备接入系统集成框架，在蓝牙交接完成后会优雅释放经典蓝牙链路，不占用原厂蓝牙音乐（A2DP）和原厂蓝牙电话（HFP）；**在无线运行中直接插入原厂有线 USB CarPlay 数据线时，无线层会自动无复位让位给原厂有线，拔线冷却后自动恢复无线**；在 GEM 绿菜单停用无线模式后即可直接恢复纯原厂行为。

### 4. 必须先安装 `chefranov/mhi2-au37x-carplay` 才能使用吗？
不是强制前置，但**强烈建议搭配 `v1.1.15 ~ v1.1.17` 使用**。未安装仪表投屏补丁时，中控主屏无线 CarPlay、全路音频与无 SIM 弹窗抑制照常工作；安装 `chefranov v1.1.15 ~ v1.1.17` 后，即可完整解锁仪表副屏地图、RGI 转向箭头、曲目与 1 Hz 进度、专辑封面、信号格及仪表双向通话控制。**注意**：`chefranov v1.2.x` 及以上版本已内置实验性原生无线 CarPlay，与本项目存在功能重叠且尚未验证共存兼容性，搭配本项目时请停留在 `v1.1.15 ~ v1.1.17`，切勿同时启用两套无线 CarPlay（请二选一）。

### 5. 会不会修改原厂 Wi‑Fi 驱动或影响以后原厂 SWDL 刷机升级？
不会。本方案完全不修改原厂 Marvell Wi‑Fi 驱动，也不修改 `/mnt/system`、`/etc/pf.conf` 与系统总控启动脚本；且包装入口内置 `/dev/ooc/startup` 启动模式检测，一旦车机进入非正常启动模式（如 SWDL 刷机）会自动旁路全部扩展、直接放行原厂进程。

### 6. 不想要了可以彻底恢复原厂吗？
可以。将 SD 卡 `ACTION.txt` 改为 `RESTORE` 运行后，会按原厂 SHA-1 逆序原子还原三份原厂业务程序，并双路径清空 `/mnt/app/mhi2_wcp`、`/mnt/ota/mhi2_wcp`（及旧版残留目录）与绿菜单 `y_mhi2_wcp.esd`；MMI 连接管理器中先前记住的设备条目可能保留，重装后可直接复用且不产生重复条目。

### 7. 可以收费代刷或二次打包出售吗？（GPLv3 合规声明）
**官方从未授权任何个人或商家收费售卖刷机包、卡包或代刷服务 —— 请勿花钱购买。** 本项目第一方源码及安装脚本基于 **GNU GPLv3** 免费开源（内置第三方合规组件 `FAAD2` GPL-2.0-or-later 与 `libopus` BSD-3-Clause，详见主仓库 [LICENSE](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/blob/main/LICENSE) 与 [THIRD_PARTY_NOTICES.txt](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/blob/main/THIRD_PARTY_NOTICES.txt)）。任何二次分发必须严格遵守 GNU GPLv3：完整保留版权与许可证声明、向接收者提供对应完整源代码，严禁闭源倒卖或冒充官方授权。

### 8. 首次连不上无线 CarPlay 或换另一台 iPhone 时怎么排查？
1. 先确认 MMI 内 **车载 Wi‑Fi 热点已开启**（热点关闭时后台会静默等待，打开后自动拉起）；
2. 进入绿菜单 `=>MHI2_WCP<= -> Show Wireless CarPlay Status`，核对 `Config switch : enabled`、`Proc ... : running(patched)`、`Daemon : running`、`Wi-Fi PSK src : sqlite_verified`；
3. 若曾在 MMI 连接管理器主动取消勾选无线设备，重新勾选即可秒连；若有多台已配对 iPhone 同时在车内，会优先连接最近成功配对的一台，12 秒宽限期未连上则自动回退尝试其余已配对设备。

### 9. 升级安装失败或紧急情况下无法进绿菜单怎么办？
- 安装器在原地升级时会先拍摄 `.prev` 快照并用 `trap` 护航，任意环节失败均自动回滚恢复原状；
- 任何情况下只需在任意 FAT32 格式 SD 卡或 U 盘根目录放置一个空文件 **`mhi2_wcp_disable`**（亦兼容旧名 `p0916_wcp_disable`）并重启车机，即可立刻免拆旁路全部扩展、回到原厂 `.orig` 程序。

### 10. 遇到问题如何正确提交反馈？
- 请先在绿菜单执行 `Export RAM Logs to SD Card`（或在 SD 根目录放 `MHI2_WCP_DUMP.TXT` 运行自定义脚本），将生成的 `MHI2_WCP_LOGS/`（含 `certprep.log` 与 `diag.txt`）或 `MHI2_WCP_DIAG/wcp-ram-dump-XX.txt` 打包附在 [GitHub Issues](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/issues)；
- 若开发者要求私下排查崩溃转储，可在 SD 根目录放置 `MHI2_WCP_GRAB_CORES.TXT` 后再导出，新增白名单 core 会存入独立目录 `MHI2_WCP_CORES/grab-NN/`（**严禁在公开 Issue 或评论区上传 core dump、原厂 EEPROM、FEC 或个人隐私信息**）。
