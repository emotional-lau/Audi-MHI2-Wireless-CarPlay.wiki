# GEM 绿菜单独立控制页

[English](GEM-Control-Menu-EN) | **简体中文**

> [!WARNING]
> **免费开源防坑与自担风险声明**
>
> - **本项目基于 GNU GPLv3 免费开源，官方从未授权任何个人或商家收费售卖刷机包、卡包或代刷服务 —— 请勿花钱购买（Free & Open Source — Do not pay for this）！**
> - 本项目及文档按“原样（AS IS）”提供，仅供车载系统与无线 CarPlay 协议研究交流。对车机系统进行任何修改、刷写、安装或卸载操作均存在固有风险（包括但不限于系统异常、功能失效、数据丢失或主机故障）。**作者（`@emotional-lau`）不对任何因参考、使用、安装、刷写或卸载本项目内容所产生的直接或间接风险与损失承担任何责任。一旦您决定进行任何刷写或安装操作，即视为您已充分知晓并同意自行承担全部风险；操作前请务必通过 M.I.B. 完成原厂完整备份。**

---

> [!IMPORTANT]
> **当前发布状态：`v0.1.0-beta.2` 已发布**
>
> - 绿菜单独立控制页已随 **`v0.1.0-beta.2`** Pre-release 正式开放（主线实车验证国行 **`MHI2_CN_AU37x_P0916`**，并纳入离线逐字节同源的 **`MHI2_CN_AU37x_P1003`** 白名单；作者仅维护上述同源分支，其余固件暂无 ETA，欢迎社区 Fork / PR）。
> - 安装后控制页落盘于 `/mnt/app/eso/hmi/engdefs/y_p0916_wcp.esd`，**拔掉 SD 卡后依然可随时在车机绿菜单中直接打开使用**，且不修改任何原厂 `.esd` 或 M.I.B. 菜单目录。

---

## 一、如何进入控制页

安装完成并重启 MMI 后，通过绿菜单组合键进入工程菜单（GEM），在顶层菜单列表中选择 **`=>P0916_WCP<=`**（无需插入 SD 卡，除非需要导出日志）。

---

## 二、5 项控制按钮与输出说明

| 菜单项 | 对应脚本 | 功能与实际行为说明 |
| :--- | :--- | :--- |
| **`Show Wireless CarPlay Status`** | `/mnt/app/p0916_wcp/gem/status.sh` | 实时查看系统健康状态（只读，不改动任何文件） |
| **`Enable Wireless CarPlay (Reboot to apply)`** | `/mnt/app/p0916_wcp/gem/enable.sh` | 移除停用标记文件，重启 MMI 后恢复无线 CarPlay 自启 |
| **`Disable Wireless CarPlay / Stock Wired (Reboot)`** | `/mnt/app/p0916_wcp/gem/disable.sh` | 写入 `/mnt/ota/p0916_wcp/disabled` 标记，重启 MMI 后**三个业务入口（`btstack` / `smartphone_integrator` / `connectionmanager`）均回落运行原厂 `.orig` 程序**，切回纯原厂有线模式 |
| **`Export RAM Logs to SD Card`** | `/mnt/app/p0916_wcp/gem/export_logs.sh` | 一键将 `/ramdisk` 内的 8 份脱敏运行日志及系统/Wi‑Fi/PF 诊断信息导出至已插入 SD 卡的 `P0916_WCP_LOGS/export-XX/` |
| **`Clear Wireless Pairing Data`** | `/mnt/app/p0916_wcp/gem/clear_pair.sh` | 位于底部分隔线与警示语下方；清除无线 HAP 配对与上次连接记录（若已插 SD 卡会自动先留存备份至 `P0916_WCP_PAIR_BAK/bak-XX/`） |

---

## 三、关键输出解读

### 1. `Show Wireless CarPlay Status` 典型健康输出
- `Free & Open Source (GPLv3)` / `Official download is free.`：开源免费防坑标识；
- `Config switch : enabled`（或 `disabled_local`）；
- `SD/USB bypass : none`（若插卡/U 盘存在 `p0916_wcp_disable` 则显示对应设备名）；
- `OOC startup : normal`（SWDL 刷机模式会自动旁路）；
- `Proc btstack / smartphone_integrator / connectionmanager : running(patched)`（启用无线时）或 `running(orig)`（停用后回落原厂时）；
- `Proc dio_manager / mfi_signer / altscreen_render / maneuver_render`：核心与仪表辅助进程存活状态；
- `Daemon : running(pid=...)`：后台运行时守护脚本存活；
- `Ramdisk usage : 2% (...)`：稳态常驻通常仅约 `~2%`；
- `Pairing store : pairing_id=yes identity=yes peers=...`：持久配对文件就绪数；
- `Wi-Fi PSK src : sqlite_verified`：表明车载热点凭据已通过只读持久化库 + PBKDF2-HMAC-SHA1 交叉校验。

### 2. `Export RAM Logs to SD Card` 导出内容
导出目录为 `<SD卡>/P0916_WCP_LOGS/export-XX/`，包含：
- 运行日志：`wcp-live.log`、`wcp_receiver.log`、`si_wcp.log`、`daemon.log`、`certprep.log`、`signer.log`、`lifecycle.log`、`wrapper.log`；
- 诊断汇总 `diag.txt`：`/ramdisk` 余量、进程列表、`uaputl` 热点/IE 槽位与连接数、`pfctl -sr`、`/mnt/ota/system/core` 核心转储目录扫描及去敏过滤后的 `sloginfo` 尾部。
- 输出均为脱敏诊断文本，提交 GitHub Issue 反馈时建议直接附带该目录压缩包。

### 3. `Disable` 按钮实际说明
- 执行 **`Disable Wireless CarPlay / Stock Wired (Reboot)`** 并重启 MMI 后，三个薄包装入口会统一回落执行原厂 `.orig` 程序（进入纯原厂有线状态，无 SIM 卡弹窗抑制与无线相关扩展均同步停用）。

---

## 四、防误触设计说明

- 出于防误触与安全考虑，绿菜单控制页**刻意不提供“一键卸载”或“立即强制重启”按钮**；
- 如需彻底卸载并按 SHA-1 还原三份原厂程序，请使用安装包 `ACTION.txt=RESTORE` 流程（见 [安装与原厂还原](Installation-and-Uninstall)）。
