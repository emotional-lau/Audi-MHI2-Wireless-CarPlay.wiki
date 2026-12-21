# Virtual Cockpit 仪表无线全套件适配

[English](Virtual-Cockpit-Integration-EN) | **简体中文**

本项目的目标是让无线 CarPlay 在 **Audi Virtual Cockpit（虚拟座舱）** 上的体验尽可能完整对齐甚至贴近有线 CarPlay。基于 **[chefranov/mhi2-au37x-carplay](https://github.com/chefranov/mhi2-au37x-carplay)（推荐 `v1.1.15 ~ v1.1.17`；`v1.2.x+` 已内置实验性原生无线 CarPlay 且尚未验证共存，搭配本项目请停留在 `v1.1.15 ~ v1.1.17`）** 提供的仪表渲染与通信底座，我们通过 **副屏视频转换中继 + 标准控制通道无线 iAP2 统一桥接**，打通了全部 7 大类仪表功能。

---

## 一、与仪表补丁的链式共存架构

1. **`LD_PRELOAD` 冒号前置链式加载**
   - 启动 `dio_manager` 时将无线 Hook 动态库排在 `libcarplay_hook.so` 之前：无线侧负责 HAP 解密、音频中继、副屏流转换与 iAP2 事件提取，再将标准屏幕/状态回调透传给后续库处理，双方零冲突。
2. **后台进程只读守护**
   - 后台守护脚本按需守护 `altscreen_render` 与 `maneuver_render` 进程存活，并绕开运行时把 `/mnt/app` 重挂载为可写的动作，确保日常行驶维持只读安全态。

---

## 二、全功能仪表无线实现矩阵

```mermaid
flowchart LR
    iPhone["iPhone (iOS CarPlay)"]
    Hook["AirPlay 运行时扩展 (dio_manager)"]
    AltRelay["副屏地图回环转换"]
    IAPBridge["无线 iAP2 解析与命令桥接"]
    PPS["QNX PPS (/ramdisk/pps/iap2/*)"]
    Bus["本地 CarplayBus 长连接 (127.0.0.1:19810)"]
    Cluster["Virtual Cockpit 渲染器 (altscreen / maneuver / rgd_hook)"]

    iPhone -->|"副屏 H.264 视频流 (ChaCha20)"| Hook
    Hook -->|"解密并转为内部格式回环"| AltRelay --> Cluster
    iPhone <-->|"HTTP POST /command (iAPSendMessage)"| Hook
    Hook <--> IAPBridge
    IAPBridge -->|"曲目 / 1 Hz 进度 / 通话状态"| PPS --> Cluster
    IAPBridge <-->|"封面 PNG / 信号格 / RGI 箭头 / 通话列表 / 双向控话 / 时区"| Bus <--> Cluster
```

| 仪表功能模块 | 具体实现方式 |
| :--- | :--- |
| **1. 仪表全屏地图（`type=111` 副屏）** | 在无线侧接收并解密 `ChaCha20-Poly1305` 加密的副屏视频流，派生产生仪表兼容会话密钥并转为本地回环流，直接送入仪表渲染器 `altscreen_render` 显示 |
| **2. 无线曲目与 1 Hz 平滑进度** | 不依赖单独高开销数据通道，直接复用标准 AirPlay HTTP `POST /command`（`iAPSendMessage`）双向收发 iAP2 消息；将曲目名/歌手/专辑/时长增量写入 `/ramdisk/pps/iap2/nowplaying`，并在 20 ms 轮询中结合 `CLOCK_MONOTONIC` 单调时钟本地推演整秒边界、按单键增量刷新进度条，同时对总时长与已播时长做 `+500 ms` 舍入对齐 |
| **3. 专辑封面实时同步** | 在无线会话中开启双通道支持（控制通道 + iAP2 `FileTransfer`），分片接收 iPhone 推送的封面图片后，在内存中缩放并编码为 `170×170` PNG 写入循环缓存槽位，通过本地 `CarplayBus` 实时通知 `coverart_hook` 更新封面（搭配 `chefranov v1.1.15 ~ v1.1.17` 回调修复，连切多曲与语音打断后均稳定刷新） |
| **4. 顶部手机信号格** | 订阅 iAP2 手机通信状态消息并经 `CarplayBus` 实时同步信号强弱与网络注册状态；无线断开时主动下发复位事件还原原厂仪表状态 |
| **5. 3D 导航转向箭头（RGI）** | 在 iAP2 配件能力声明中启用导航路由引导组件，实时解析引导与机动点消息并通过 `CarplayBus` 驱动 `rgd_hook` / `maneuver_render` 渲染 3D 转向卡片，取消导航时自动清零复位 |
| **6. 通话列表、弹窗与双向控话** | 在 `PPS` 读取器启动前抢先建齐 `nowplaying` 与 `telephony` 节点消除订阅竞态；订阅最近通话列表与实时通话状态实现来/去电弹窗与仪表选号拨出，并通过非阻塞 `CarplayBus` 长连接接收仪表侧按钮指令（接听/挂断/保持/切换/静音），反向映射为标准 iAP2 控话指令发送给 iPhone |
| **7. 全球动态时区与夏令时校准** | 接入标准 iAP2 `DeviceTimeUpdate` 消息，按本地覆盖设置、POSIX 时区与手机实时上报的分钟偏移及夏令时（DST）自动同步 `CarplayBus` 时区偏移；检测到时区或夏令时切换时在毫秒级内自动重推通话记录时间戳，无需手动改表 |
