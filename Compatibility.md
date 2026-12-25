# 固件兼容与前置条件

[English](Compatibility-EN) | **简体中文**

> [!WARNING]
> **免费开源防坑与自担风险声明**
>
> 本项目基于 **GNU GPLv3** 免费开源，官方从未授权任何个人或商家收费售卖（请勿花钱购买），按“原样（AS IS）”提供，仅供车载系统与无线 CarPlay 协议研究交流。对车机系统进行任何修改、刷写、安装或卸载操作均存在固有风险（包括但不限于系统异常、功能失效、数据丢失或主机故障）。**作者（`@emotional-lau`）不对任何因参考、使用、安装、刷写或卸载本项目内容所产生的直接或间接风险与损失承担任何责任。一旦您决定进行任何刷写或安装操作，即视为您已充分知晓并同意自行承担全部风险；操作前请务必通过 M.I.B. 完成原厂完整备份。**

---

> [!IMPORTANT]
> **当前 Release 适配声明（正式版 [`v1.0.0`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v1.0.0)）**
>
> - **正式版 `v1.0.0` 现已发布（2026-12-25，CN 国行多固件首发）**：正式支持国行 **`MHI2_CN_AU37x_P0916`（MU0916）**（含同源白名单 **`MHI2_CN_AU37x_P1003`**）与国行 **`MHI2_CN_AUG22_K0730`（MU0729 / `052PROD`）**。
> - **后续版本规划**：EU 欧版固件（`MHI2_ER_AU57x_K3663`、`MHI2_ER_AUG22_K3344 / K3346`）与国行 `AU57x K1006_2` 测试版**待实车测试结束后将在后续正式版合入**；**单一包多固件支持**也将**视实际情况而定**评估加入。欢迎社区开发者 Fork 或提交 PR。

---

## 一、支持与排除的硬件/固件平台

| 分类 | 平台与固件特征 | 支持状态 |
| :--- | :--- | :--- |
| **国行 AU37x（8V A3/S3/RS3）** | 奥迪经典 Harman MHI2（NVIDIA Tegra，QNX 6.5 ARM32）：**`MHI2_CN_AU37x_P0916`**（MU0916）及同源白名单 **`MHI2_CN_AU37x_P1003`**（MU0916） | ✅ **正式支持（[`v1.0.0`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v1.0.0)）**：`MHI2-Wireless-CarPlay-v1.0.0-P0916-P1003.zip`（`P1003` 离线逐字节核验 5 份核心程序 100% 一致，严格执行三份原厂 SHA-1 门禁） |
| **国行 AUG22（B9 A4L/A5/Q5、4M Q7）** | 奥迪经典 Harman MHI2（NVIDIA Tegra，QNX 6.5 ARM32）：**`MHI2_CN_AUG22_K0730`**（MU0729 / `052PROD`） | ✅ **正式支持（[`v1.0.0`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v1.0.0)）**：`MHI2-Wireless-CarPlay-v1.0.0-K0730-052PROD.zip`（中控 `1024×480` 实车点亮全通过；不含 `053PROD`） |
| **国行 AU57x（C7.5 A6L/A7）** | 奥迪经典 Harman MHI2（NVIDIA Tegra，QNX 6.5 ARM32）：**`MHI2_CN_AU57x_K1006_2`**（MU1005） | 🧪 **社区实验测试中**：已发布独立实验 Pre-release，待实车测试收口后合入后续正式版 |
| **欧版 EU 固件（AU57x / AUG22）** | **`MHI2_ER_AU57x_K3663`**（MU1425）、**`MHI2_ER_AUG22_K3344 / K3346`**（MU1438） | 🧪 **社区实验测试中**：均已发布独立实验 Pre-release，待测试结束后于后续正式版加入 EU 固件支持 |
| **欧版同源评估样本** | **`MHI2_ER_AU37x_P5089`**（MU1326） | 📋 仅完成离线只读可行性评估，尚未开工 |
| **其他经典 Tegra MHI2** | 同平台其他地区或车型固件（如其他 `MHI2_ER_*`、`MHI2_US_*` 等） | ⏳ **适配未定（无 ETA，欢迎社区 Fork / PR）** |
| **非经典 MHI2 平台** | 高通 `MHI2Q_*`、早期 `MHIG_*`、Technisat/Preh `MST2_*`、下一代 `MH2P_*` | ❌ **不支持（架构完全不同）** |

> [!NOTE]
> 如果你运行的是经典 Harman Tegra `MHI2_*` 固件并希望参与社区固件分布摸底，欢迎前往主仓库 [GitHub Discussions](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/discussions) 回复你的车型与完整 `Train` 版本号（暂无需上传任何文件）。

---

## 二、车辆端必要前置条件

要运行本无线 CarPlay 方案，目标车机必须同时满足以下 4 项硬件与基础软件条件：

1. **原厂车载 Wi‑Fi 热点硬件（`uap0`）**
   - 车机需具备原厂内置 2.4/5 GHz Wi‑Fi 热点模块（能在系统内正常开启车载热点并提供热点配置）。无 Wi‑Fi 硬件的低配主机无法使用无线连接。
2. **已开通并正常工作的原厂有线 Apple CarPlay**
   - 车机需已具备合法/正常的原厂 CarPlay FEC 授权与可用原厂有线 CarPlay 环境，并内置原厂 `libairplay.so (210.81)` 及蓝牙/系统集成组件。
3. **已安装 M.I.B.（More Incredible Bash）**
   - 用于提供绿菜单自定义脚本入口与事前的完整原厂备份能力（安装任何修改前，务必先通过 M.I.B. 备份原厂固件数据）。
4. **可正常配对的经典蓝牙（HFP / A2DP）**
   - iPhone 需与车机完成基础蓝牙配对，无线启动阶段的发现与 Wi‑Fi 交接依赖已配对的经典蓝牙加密链路。

---

## 三、既有系统与第三方补丁共存矩阵

| 车机既有功能 / 第三方补丁 | 共存与兼容性 | 实现机制说明 |
| :--- | :--- | :--- |
| **原厂有线 USB CarPlay** | ✅ **100% 保留** | 无线虚拟设备与原厂有线 USB 通道隔离运行；停用无线模式不影响原厂有线功能；无线运行中插入 CarPlay USB 数据线会自动无复位让位给原厂有线、拔线防抖冷却后自动恢复无线（已实车验证通过） |
| **原厂车载蓝牙（A2DP / HFP）** | ✅ **100% 保留** | 无线 CarPlay 会话建连后优雅释放经典蓝牙链路；断开无线 CarPlay 后车机原厂蓝牙功能完整保持 |
| **4G/5G 手机蜂窝数据上网** | ✅ **正常保留** | 屏蔽车载热点触发的无 SIM 卡错误弹窗，不劫持手机蜂窝流量路由 |
| **[chefranov/mhi2-au37x-carplay](https://github.com/chefranov/mhi2-au37x-carplay)（`v1.1.15 ~ v1.1.17`）** | ✅ **完全兼容并打通无线全功能** | 通过 `LD_PRELOAD` 链式前置与本地 `CarplayBus` 协议桥接共存；**推荐搭配 `v1.1.15 ~ v1.1.17`**，可开箱获得 Virtual Cockpit 专辑封面、副屏地图、RGI 箭头、曲目进度、信号格与双向电话全套无线功能 |
| **未安装仪表投屏补丁的纯原厂车机** | ✅ **兼容主屏与音频** | 自动识别仪表插件是否存在：未装仪表补丁时，主屏 CarPlay、全路音频、无 SIM 抑制与原厂基础通道照常工作 |

> [!NOTE]
> **关于 `chefranov v1.2.x` 及以上版本的共存提醒**：`chefranov/mhi2-au37x-carplay` 自 `v1.2.x` 起已内置实验性原生无线 CarPlay，与本项目无线链路存在功能重叠且尚未验证共存兼容性。如需与本项目搭配使用，请停留在 **`v1.1.15 ~ v1.1.17`**，切勿同时启用两套无线 CarPlay（请二选一）。
