# 安装与原厂还原指南

[English](Installation-and-Uninstall-EN) | **简体中文**

> [!WARNING]
> **免费开源防坑与自担风险声明**
>
> - **本项目基于 GNU GPLv3 免费开源，官方从未授权任何个人或商家收费售卖刷机包、卡包或代刷服务 —— 请勿花钱购买（Free & Open Source — Do not pay for this）！**
> - 本项目及文档按“原样（AS IS）”提供，仅供车载电子系统、QNX 架构及无线 CarPlay 协议研究交流。对车机系统进行任何修改、刷写、安装或卸载操作均存在固有风险（包括但不限于系统异常、功能失效、数据丢失或主机故障）。**作者（`@emotional-lau`）不对任何因参考、使用、安装、刷写或卸载本项目内容所产生的直接或间接风险与损失承担任何责任。一旦您决定进行任何刷写或安装操作，即视为您已充分知晓并同意自行承担全部风险；操作前请务必通过 M.I.B. 完成原厂完整备份。**

---

> [!IMPORTANT]
> **当前发布版本：`v0.1.0-beta.2`（Pre-release）**
>
> - **适配固件与校验锁**：主线实车验证适配国行奥迪经典 Harman MHI2（NVIDIA Tegra，QNX 6.5 ARM32）**`MHI2_CN_AU37x_P0916`（MU0916）**；并将经离线逐字节核验 5 份核心程序与原厂依赖 100% 一致的同源固件 **`MHI2_CN_AU37x_P1003`（MU0916）** 纳入安装器 `CachedTrain.txt` 白名单（作者本人暂无 `P1003` 实车，欢迎做好 M.I.B. 备份后反馈）。安装器严格校验 `CachedTrain.txt` 白名单与三份原厂程序 SHA-1，非目标固件会自动拒绝安装。
> - **维护边界**：作者本人仅维护国行 `MHI2_CN_AU37x_P0916`（及核心二进制 100% 同源的 `MHI2_CN_AU37x_P1003`），其余经典 MHI2 固件暂无适配计划（无 ETA），欢迎社区开发者 Fork 或提交 PR。
> - **零原厂二进制分发**：发布包内不含任何改写后的奥迪/哈曼原厂程序，全部补丁均在车机端校验原厂 SHA-1 后由内置 `wcp_patch` 现场合成（已于 2026 年 12 月 21 日完成 `v0.1.0-beta.2` 自车闭环验收）。

---

## 一、下载与完整性校验

前往 GitHub Releases 下载官方预发布包：**[`v0.1.0-beta.2`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v0.1.0-beta.2)**

| 发布文件 | 体积 | 校验值 |
| :--- | :--- | :--- |
| `P0916-Native-Wireless-CarPlay-v0.1.0-beta.2.zip` | `428,945 B` | **ZIP SHA-256**：`57aabc1a3f38a38a5a8a775022e10c3e43f876618cee213d17d0d1a60a4c93d9` |
| `P0916-Native-Wireless-CarPlay-v0.1.0-beta.2.zip.sha256` | — | 与上表一致 |
| 包内 `mod/wcp_p0916/manifest.txt`（19 项清单） | — | **Manifest SHA-1**：`57a8b63500c0153f5b58c3d11c2bba98c3ade24f` |

下载并解压后，建议先在电脑端核对压缩包与包内全部 27 个文件的 SHA-256：

```powershell
# Windows PowerShell 核对压缩包
Get-FileHash -Algorithm SHA256 .\P0916-Native-Wireless-CarPlay-v0.1.0-beta.2.zip
```

```sh
# macOS / Linux 解压目录内核对全部文件
sha256sum -c SHA256SUMS.txt
```

---

## 二、安装前准备

1. **确认前置条件**：请先核对 [固件兼容与前置条件](Compatibility) 中的 4 项条件（原厂车载 Wi‑Fi 热点 `uap0`、已激活可用的原厂有线 USB CarPlay、已安装 M.I.B.、iPhone 已完成原厂经典蓝牙配对；如需要 Virtual Cockpit 仪表地图/曲目/封面/信号格/RGI/双向通话等全套无线扩展，建议提前安装 `chefranov/mhi2-au37x-carplay` `v1.1.15 ~ v1.1.17`；注意 `v1.2.x` 及以上版本已内置实验性原生无线 CarPlay 且尚未验证共存，如需与本项目搭配请勿升级至 `v1.2.x+`，切勿同时启用两套无线 CarPlay）。
2. **完成 M.I.B. 原厂备份**：强烈建议先通过 M.I.B. 备份原厂固件并妥善留存到电脑。
3. **准备 FAT32 格式 SD 卡**：
   - 如果 SD 卡根目录原本已存在 `mod/custom.sh`（例如先前安装过其他自定义脚本），请先将其备份到电脑；
   - 将发布包解压后的 **`mod/custom.sh`** 与 **`mod/wcp_p0916/`** 复制到 SD 卡根目录下的 `mod/` 目录中，保持目录结构如下：

```text
<SD卡根目录>/
└── mod/
    ├── custom.sh
    └── wcp_p0916/
        ├── ACTION.txt          # 默认第一行为 CHECK（只读预检）
        ├── manifest.txt
        ├── wcp_installer.sh
        ├── tools/wcp_patch
        ├── payload/
        ├── wrappers/
        ├── runtime/
        └── gem/
```

---

## 三、标准安装流程（M.I.B. 绿菜单）

> [!TIP]
> 压缩包默认将 `mod/wcp_p0916/ACTION.txt` 设为只读 **`CHECK`**，直接运行不会对车机写入任何闪存改动。

### 1. 只读环境预检（`CHECK`）
1. 将 SD 卡插入车机 **SD1** 卡槽，打开红/绿工程菜单进入 **`M.I.B. -> Run Custom Script`**。
2. 等待脚本执行完毕，确认屏幕输出：
   - `Firmware train lock : PASS (...)`
   - `Install state : stock`（首次安装）或 `installed`（原地升级）
   - `Package files : PASS`
   - `P0916 CHECK: PASS`
3. 预检同时会在屏幕汇报与 `chefranov/mhi2-au37x-carplay`（`libcarplay_hook.so` / `coverart_hook.jar`）的共存检测状态，并在 SD 卡 `P0916_DIAG/wcp-installer-XX.log` 写入脱敏日志。若出现 `ERROR`，请先查看该日志排查，切勿跳过预检。

### 2. 车机端现场打补丁与安装（`INSTALL`）
1. 将 SD 卡插回电脑（或通过 SSH 直接编辑），用纯文本编辑器将 `mod/wcp_p0916/ACTION.txt` 第一行从 `CHECK` 改为 **`INSTALL`**（保持纯 LF 换行，仅此一词）。
2. 插回 SD1 卡槽，再次进入 **`M.I.B. -> Run Custom Script`**。
3. 安装器将自动顺序执行以下事务化操作（任意一步出错即通过 `trap` 自动回滚并恢复 `/mnt/app` 原始挂载状态）：
   - 首次安装时先将三份原厂程序备份到 SD 卡 **`P0916_WCP_BACKUP/stock/`** 并复核 SHA-1；
   - 将 `/mnt/app` 重挂载为可写，先用内置 `wcp_patch` 核验三份原厂程序 SHA-1 后现场合成目标载荷至临时区并再次复核目标 SHA-1；
   - 部署独立隔离目录 `/mnt/app/p0916_wcp/`、三个约十行的业务薄包装入口（保留原厂 `.orig` 基线）以及拔卡可用的独立 GEM 控制页 `/mnt/app/eso/hmi/engdefs/y_p0916_wcp.esd`；
   - **原地升级**：保留已有 `.orig` 基线与 `/mnt/ota/p0916_wcp/pair/` 持久配对文件，仅原子替换运行时载荷与脚本（升级前先拍摄 `.prev` 快照用于异常回滚，成功后自动清理）。**从 `v0.1.0-beta.1` 原地升级**无需卸载，首次启动会自动生成配对 UUID 并清理 `beta.1` 遗留的孤儿 `identity.v1`；若先前在 GEM 中执行过 `Disable`，升级后在 GEM 中点一次 `Enable Wireless CarPlay (Reboot to apply)` 并重启即可；
   - 自动 `sync` 并恢复 `/mnt/app` 只读挂载。
4. 确认屏幕出现 **`P0916 INSTALL: PASS (reboot MMI to start Wireless CarPlay).`**。

### 3. 拔卡重启并首次连接
1. 退出工程菜单并拔出 SD 卡，长按 MMI 重启组合键重启车机。
2. 车机冷启动后，确认 MMI 中车载 Wi‑Fi 热点已打开；已与车机完成蓝牙配对的 iPhone 会在约十余秒内自动完成蓝牙 iAP2 鉴权与 Wi‑Fi 交接，直接弹出无线 CarPlay。
3. **日常提示**：拔卡即可长期使用。若在无线运行期间插入原厂有线 USB CarPlay 数据线，无线虚拟设备会自动无复位让位给原厂有线，拔线防抖冷却后自动恢复无线。

---

## 四、可选：SSH 命令行直接执行

已打开 SSH 的车机也可在插入 SD 卡后通过终端直接执行同一套安装引擎：

```sh
# 1) 只读预检
/bin/sh /fs/sda0/mod/wcp_p0916/wcp_installer.sh check --pkg-dir /fs/sda0/mod/wcp_p0916 --sd-dir /fs/sda0

# 2) 安装或原地升级
/bin/sh /fs/sda0/mod/wcp_p0916/wcp_installer.sh install --pkg-dir /fs/sda0/mod/wcp_p0916 --sd-dir /fs/sda0

# 3) 查看当前安装与共存状态
/bin/sh /fs/sda0/mod/wcp_p0916/wcp_installer.sh status --pkg-dir /fs/sda0/mod/wcp_p0916 --sd-dir /fs/sda0

# 4) 还原原厂程序并清理项目自有文件
/bin/sh /fs/sda0/mod/wcp_p0916/wcp_installer.sh restore --pkg-dir /fs/sda0/mod/wcp_p0916 --sd-dir /fs/sda0
```

---

## 五、应急旁路、原厂还原（`RESTORE`）与诊断导出

### 1. 免拆应急旁路（无需卸载）
- 在任意 FAT32 格式 SD 卡或 U 盘根目录放置一个名为 **`p0916_wcp_disable`**（大写亦可）的空文件，插入车机并重启 MMI，三个业务薄包装入口会立即旁路全部扩展并直接启动原厂 `.orig` 程序；
- 当车机进入非正常启动模式（如官方 **SWDL** 刷机升级）时，包装入口同样会自动旁路全部扩展。

### 2. SHA-1 逐字节还原原厂程序与清理自有文件（`RESTORE`）
如需彻底移除本项目并恢复纯原厂状态：
1. 将 SD 卡 `mod/wcp_p0916/ACTION.txt` 第一行改为 **`RESTORE`**，插入 SD1 卡槽；
2. 运行 **`M.I.B. -> Run Custom Script`**；
3. 安装器将按逆序（`connectionmanager` → `smartphone_integrator` → `btstack`）核验 `.orig`（或 SD 卡 `P0916_WCP_BACKUP/stock/`）SHA-1 后原子还原三份原厂程序并删除 `.orig`，停止后台守护进程、清理 `/ramdisk` 临时文件与 Wi‑Fi Vendor IE 槽位、恢复防火墙并删除 `y_p0916_wcp.esd`、`/mnt/app/p0916_wcp` 与 `/mnt/ota/p0916_wcp`；
4. 确认输出 **`P0916 RESTORE: PASS (stock programs restored, reboot MMI).`** 后拔卡重启 MMI。

> [!NOTE]
> `RESTORE` 保证三份原厂二进制逐字节恢复且清除全部项目自有目录与 GEM 菜单；MMI 连接管理器内部此前记忆的无线设备列表条目可能保留，不影响原厂使用，后续若重装可直接复用且不会产生重复条目。

### 3. 应急 RAM 诊断快照（`DUMP`）
- 如不方便进入 GEM 菜单导出日志，可在 SD 卡根目录新建空文件 **`P0916_WCP_DUMP.TXT`**（或将 `ACTION.txt` 改为 `DUMP`），插卡运行 `M.I.B. -> Run Custom Script`，即可在 SD 卡 **`P0916_DIAG/wcp-ram-dump-XX.txt`** 生成完整脱敏快照（覆盖 `/ramdisk` 状态、进程表、Wi‑Fi/PF、`certprep.log` 等 8 份日志及过滤后的 `sloginfo`）。

> [!NOTE]
> 绿菜单控制页操作详见：[GEM 绿菜单控制页](GEM-Control-Menu)；架构与防砖设计详见：[脱卡自启与原厂还原架构](Auto-Start-and-Clean-Restore)。
