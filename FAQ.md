# 常见问题 FAQ

[English](FAQ-EN) | **简体中文**

> [!WARNING]
> **免费开源防坑与自担风险声明**
>
> - **本项目基于 GNU GPLv3 免费开源，官方从未授权任何个人或商家收费售卖刷机包、卡包或代刷服务 —— 请勿花钱购买（Free & Open Source — Do not pay for this）！**
> - 本项目及文档按“原样（AS IS）”提供，仅供车载电子系统、QNX 架构及无线 CarPlay 协议研究交流。对车机系统进行任何修改、刷写、安装或卸载操作均存在固有风险（包括但不限于系统异常、功能失效、数据丢失或主机故障）。**作者（`@emotional-lau`）不对任何因参考、使用、安装、刷写或卸载本项目内容所产生的直接或间接风险与损失承担任何责任。一旦您决定进行任何刷写或安装操作，即视为您已充分知晓并同意自行承担全部风险；操作前请务必通过 M.I.B. 完成原厂完整备份。**

---

> [!IMPORTANT]
> **当前发布状态：`v0.1.0-beta.2`（Pre-release）现已发布**
>
> - 完整 GPLv3 源码与最新公开 Pre-release **`v0.1.0-beta.2`** 现已发布：主线实车验证适配国行 **`MHI2_CN_AU37x_P0916`（MU0916）**，并纳入离线逐字节核验 5 份核心程序 100% 一致的同源固件 **`MHI2_CN_AU37x_P1003`（MU0916）** 白名单；其余固件适配暂无计划（无 ETA），欢迎社区开发者 Fork 或提交 PR。

---

### 1. `v0.1.0-beta.2` 已包含哪些实车能力？目前有哪些已知低危项？
- **已实车闭环验证的能力**：脱卡冷启动开机自启（`/ramdisk ~2%`）、原生 `wcp_wifi_cfg --gen-uuid` 全新配对（不依赖 `tr` 且自动清理 `beta.1` 遗留孤儿 `identity.v1`）、并发 `AirPlayReceiverSessionTearDown` 拆流串行化与 `mdnsd` 退出（`-65563`）熔断停拨加固、多台 iPhone 通用调度与真实 UTF-8 设备名显示（`<设备名> (WiFi)`）、主动取消勾选与被动断连分离、插拔 USB 有线 CarPlay 自动无复位避让、48 kHz AAC-LC（`FAAD2 2.11.4` 纯 C 定点解码）+ 16 kHz Opus 全路零欠载音频、Virtual Cockpit 仪表全套件（搭配 `chefranov v1.1.15 ~ v1.1.17`）、拔卡 GEM 绿菜单控制页（含 `certprep.log` 导出）、无 SIM 卡弹窗抑制，以及零原厂二进制的现场差分安装与按 SHA-1 还原原厂程序闭环。
- **已知低危项**：
  1. 部分第三方音乐 App（如网易云音乐）在少数曲目的分包更新路径下，偶发仪表曲目总时长归零；Apple Music 等标准曲目显示正常，不影响音频播放与后续切歌。
  2. 原地升级、切换有线或长时间驻留后如遇偶发首次连接中断，通常会在下一次重拨后自恢复。

### 2. 支持我的车机固件吗？（例如 `MHI2_CN_AU37x_P1003`、`MHI2_ER_*`、`MHI2_US_*`、`MHI2Q_*`、`MST2_*`）
- **当前 Release 主线适配国行 `MHI2_CN_AU37x_P0916`（MU0916），并在 `v0.1.0-beta.2` 起纳入同源固件 `MHI2_CN_AU37x_P1003`（MU0916）白名单**（离线逐字节核验确认 `P1003` 的 5 份核心业务程序与原厂依赖均与 `P0916` 100% 一致，底层仍严格校验三份原厂程序 SHA-1；作者本人暂无 `P1003` 实车，欢迎做好 M.I.B. 完整原厂备份后测试反馈）。
- 欧版 `MHI2_ER_AU37x_P5089` (MU1326) 与 `MHI2_ER_AUG22_K3346 / K3344` (MU1438) 仅完成了离线只读可行性评估（尚未开工），**其余经典 Tegra `MHI2_*` 固件适配计划均未定（无 ETA），欢迎社区开发者基于 GPLv3 源码 Fork 或提交 PR 适配**。
- 高通 `MHI2Q_*`、`MHIG_*`、`MST2_*` 与 `MH2P_*` 硬件/系统架构完全不同，**不在本项目支持范围内**。

### 3. 安装后原厂有线 USB CarPlay 和原厂蓝牙还能正常使用吗？
可以 100% 保留。无线会话以独立虚拟设备接入系统集成框架，在蓝牙交接完成后会优雅释放经典蓝牙链路，不占用原厂蓝牙音乐（A2DP）和原厂蓝牙电话（HFP）；**在无线运行中直接插入原厂有线 USB CarPlay 数据线时，无线层会自动无复位让位给原厂有线，拔线冷却后自动恢复无线**；在 GEM 绿菜单停用无线模式后即可直接恢复纯原厂行为。

### 4. 必须先安装 `chefranov/mhi2-au37x-carplay` 才能使用吗？
不是强制前置，但**强烈建议搭配 `v1.1.15 ~ v1.1.17` 使用**。未安装仪表投屏补丁时，中控主屏无线 CarPlay、全路音频与无 SIM 弹窗抑制照常工作；安装 `chefranov v1.1.15 ~ v1.1.17` 后，即可完整解锁仪表副屏地图、RGI 转向箭头、曲目与 1 Hz 进度、专辑封面、信号格及仪表双向通话控制。**注意**：`chefranov v1.2.x` 及以上版本已内置实验性原生无线 CarPlay，与本项目存在功能重叠且尚未验证共存兼容性，搭配本项目时请停留在 `v1.1.15 ~ v1.1.17`，切勿同时启用两套无线 CarPlay（请二选一）。

### 5. 会不会修改原厂 Wi‑Fi 驱动或影响以后原厂 SWDL 刷机升级？
不会。本方案完全不修改原厂 Marvell Wi‑Fi 驱动，也不修改 `/mnt/system`、`/etc/pf.conf` 与系统总控启动脚本；且包装入口内置 `/dev/ooc/startup` 启动模式检测，一旦车机进入非正常启动模式（如 SWDL 刷机）会自动旁路全部扩展、直接放行原厂进程。

### 6. 不想要了可以彻底恢复原厂吗？
可以。将 SD 卡 `ACTION.txt` 改为 `RESTORE` 运行后，会按原厂 SHA-1 逆序原子还原三份原厂业务程序，并清空 `/mnt/app/p0916_wcp`、`/mnt/ota/p0916_wcp` 与绿菜单 `y_p0916_wcp.esd`；MMI 连接管理器中先前记住的设备条目可能保留，重装后可直接复用且不产生重复条目。

### 7. 可以收费代刷或二次打包出售吗？（GPLv3 合规声明）
**官方从未授权任何个人或商家收费售卖刷机包、卡包或代刷服务 —— 请勿花钱购买。** 本项目第一方源码及安装脚本基于 **GNU GPLv3** 免费开源（内置第三方合规组件 `FAAD2` GPL-2.0-or-later 与 `libopus` BSD-3-Clause，详见主仓库 [LICENSE](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/blob/main/LICENSE) 与 [THIRD_PARTY_NOTICES.txt](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/blob/main/THIRD_PARTY_NOTICES.txt)）。任何二次分发必须严格遵守 GNU GPLv3：完整保留版权与许可证声明、向接收者提供对应完整源代码，严禁闭源倒卖或冒充官方授权。

### 8. 首次连不上无线 CarPlay 或换另一台 iPhone 时怎么排查？
1. 先确认 MMI 内 **车载 Wi‑Fi 热点已开启**（热点关闭时后台会静默等待，打开后自动拉起）；
2. 进入绿菜单 `=>P0916_WCP<= -> Show Wireless CarPlay Status`，核对 `Config switch : enabled`、`Proc ... : running(patched)`、`Daemon : running`、`Wi-Fi PSK src : sqlite_verified`；
3. 若曾在 MMI 连接管理器主动取消勾选无线设备，重新勾选即可秒连；若有多台已配对 iPhone 同时在车内，会优先连接最近成功配对的一台，12 秒宽限期未连上则自动回退尝试其余已配对设备。

### 9. 升级安装失败或紧急情况下无法进绿菜单怎么办？
- 安装器在原地升级时会先拍摄 `.prev` 快照并用 `trap` 护航，任意环节失败均自动回滚恢复原状；
- 任何情况下只需在任意 FAT32 格式 SD 卡或 U 盘根目录放置一个空文件 **`p0916_wcp_disable`** 并重启车机，即可立刻免拆旁路全部扩展、回到原厂 `.orig` 程序。

### 10. 遇到问题如何正确提交反馈？
- 请先在绿菜单执行 `Export RAM Logs to SD Card`（或在 SD 根目录放 `P0916_WCP_DUMP.TXT` 运行自定义脚本），将生成的 `P0916_WCP_LOGS/`（含 `certprep.log` 与 `diag.txt`）或 `P0916_DIAG/wcp-ram-dump-XX.txt` 打包附在 [GitHub Issues](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/issues)；
- **切勿在公开 Issue 或评论区上传任何原厂 EEPROM、FEC、持久分区备份或个人隐私信息。**
