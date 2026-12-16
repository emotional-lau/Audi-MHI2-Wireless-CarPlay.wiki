# 总体架构与模块分工

[English](Architecture-Overview-EN) | **简体中文**

本项目的核心设计原则是：**不从零重写整套 CarPlay 协议栈，而是复用奥迪 MHI2 车机原厂已有的蓝牙栈、车载 Wi‑Fi 热点（`uap0`）、MFi 协处理器、系统集成框架以及 `libairplay.so (210.81)` 媒体管线**。通过在关键服务边界进行极小侵入的扩展，在 QNX 6.5 ARM32 车机上跑通端到端无线 CarPlay。

---

## 一、端到端系统架构图

```mermaid
flowchart LR
    iPhone["iPhone (iOS CarPlay)"]
    BT["蓝牙服务扩展层 (btstack)"]
    Signer["MFi 签名辅助进程 (独立进程)"]
    Daemon["网络与热点守护进程 (Wi-Fi IE + PF)"]
    SI["系统集成层 (smartphone_integrator)"]
    CM["连接管理器 (connectionmanager)"]
    DIO["原厂 AirPlay 运行时扩展 (dio_manager + LD_PRELOAD)"]
    StockMMI["原厂主屏显示 / nvaudio 音频 / MMI 旋钮"]
    VC["Virtual Cockpit 仪表扩展 (chefranov)"]

    iPhone <-->|"蓝牙 RFCOMM / iAP2 鉴权与 Wi-Fi 交接"| BT
    BT <-->|"本地 IPC 签名请求"| Signer
    Daemon -->|"运行时配置与空闲 IE / 精简 PF 规则"| iPhone
    BT -->|"触发无线会话"| SI
    SI -->|"拉起与生命周期托管 (前置 LD_PRELOAD)"| DIO
    CM -.->|"抑制无 SIM 弹窗"| StockMMI
    iPhone <-->|"Wi-Fi HAP 控制面 + ChaCha20 事件面"| DIO
    iPhone -->|"H.264 视频流 / AAC-LC & Opus 音频流"| DIO
    DIO -->|"主屏画面 / 解码 PCM / 双向语音"| StockMMI
    DIO -->|"副屏地图回环 / 统一 iAP2 桥接 (PPS + CarplayBus)"| VC
```

---

## 二、核心设计原则

| 设计原则 | 具体体现 |
| :--- | :--- |
| **最大化复用原厂能力** | 视频解码与渲染、触摸/旋钮输入、车机音频混音（`nvaudio`）以及系统状态管理全部走原厂通路，仅补齐原厂缺失的无线鉴权、HAP 加密与无线音频拆解桥接 |
| **极小化系统触点** | 不替换系统总控进程与开机脚本，不改动 `/mnt/system`、`/etc/pf.conf` 与原厂 Wi‑Fi 驱动，把变动收拢在独立隔离目录与 3 个业务入口包装层 |
| **彻底去单车硬编码** | 车机热点密码、AP 状态、本机蓝牙地址、配件身份信息与 Wi‑Fi Vendor IE 槽位全部在运行时从车机系统动态读取，无需每台车单独编译 |
| **原厂体验零退化** | 原厂有线 USB CarPlay、原厂蓝牙 A2DP/HFP 音频与通话、手机 4G/5G 蜂窝上网均完整保留，且停用无线模式即可一键回到纯原厂行为 |
| **Clean-room 原创与零原厂分发** | 所有扩展逻辑均为独立原创 C 与 POSIX Shell 实现（集成开源合规音频组件 `FAAD2` + `libopus`）；已实车验证的 `v0.1.0-beta.1` 安装包采用车机端原厂 SHA-1 校验与现场差分合成机制，不随包分发任何原厂二进制 |

---

## 三、六大核心模块职责划分

1. **蓝牙多机发现与 iAP2 交接层（[详见蓝牙与 Wi‑Fi 篇](Bluetooth-and-WiFi-Handover)）**
   - 在原生蓝牙协议栈中扩展多设备扫描与安全门控，完成 iAP2 链路协商、通过独立辅助进程调用原厂 MFi 硬件签名、下发无线热点凭据与 CarPlay 会话参数，并在无线接管后优雅释放经典蓝牙链路。
2. **动态配置、Wi‑Fi IE 与网络守护（[详见蓝牙与 Wi‑Fi 篇](Bluetooth-and-WiFi-Handover)）**
   - 运行时只读解析车机热点数据库并与活跃 AP 配置做 PBKDF2-HMAC-SHA1 交叉校验，在热点就绪时一次性写入自适应空闲槽位的 Wi‑Fi Vendor IE 并加载精简 PF 放行规则，活跃会话期间保持静默零轮询。
3. **系统集成托管与无 SIM 弹窗抑制（[详见 AirPlay 与音频篇](AirPlay-and-Audio)）**
   - 由 `smartphone_integrator` 以虚拟无线设备身份托管 `dio_manager`，通过冒号前置 `LD_PRELOAD` 与仪表补丁实现无冲突链式共存，并处理冷启动发现竞态与重连状态同步；同步在 `connectionmanager` 中抑制热点连接引起的无 SIM 卡提示弹窗。
4. **AirPlay `210.81` 运行时扩展与全路无线音频（[详见 AirPlay 与音频篇](AirPlay-and-Audio)）**
   - 接管并扩展原厂 `libairplay.so (210.81)` 的无线 HAP 配对（SRP-6a / X25519 / Ed25519）与 `ChaCha20-Poly1305` 控制/事件加密；分离声明主媒体（48 kHz AAC-LC）与导航/通话/Siri（16 kHz Opus 双向），结合预充缓冲与实时调度优先级向原厂音频通路平稳回喂 PCM。
5. **Virtual Cockpit 仪表无线全套件桥接（[详见仪表集成篇](Virtual-Cockpit-Integration)）**
   - 对副屏地图视频流做解密并本地回环转发至仪表渲染器；通过标准 AirPlay HTTP 控制通道复用无线 iAP2 消息，统一向 QNX PPS 与本地 `CarplayBus` 推送曲目/1 Hz 平滑进度、专辑封面、信号格、3D RGI 转向箭头、双向通话控制与全球动态时区。
6. **脱卡冷启动与原厂还原体系（[详见脱卡自启篇](Auto-Start-and-Clean-Restore)）**
   - 基于三道防砖护栏、只读载荷与持久配对分离存储、纯内存实时日志以及 GEM 绿菜单独立控制页，实现拔卡冷启动直连与按 SHA-1 校验逐字节还原三份原厂程序并清理全部自有文件与 GEM 菜单。
