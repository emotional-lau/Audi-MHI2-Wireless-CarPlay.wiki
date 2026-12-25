# 第三方 VC 补丁对接约定（`hooks.d/`）

[English](Third-Party-VC-Hooks-EN) | **简体中文**

本页公开说明 **MHI2 Wireless CarPlay（`v1.0.0+`）** 与第三方 Audi Virtual Cockpit（虚拟座舱仪表）扩展补丁的稳定对接契约，方便外部扩展（如 `chefranov/mhi2-au37x-carplay`、`top11r/mhi2-aug22-carplay`、`mhi2-k3346-carplay-vc`、`57Q`、`cursor_sup.sh`、`vc_render` 等）自助联动，无需修改无线核心二进制。

---

## 一、四层稳定对接契约

1. **`LD_PRELOAD` 冒号前置链式加载（`smartphone_integrator`）**
   - 无线扩展在拉起 `dio_manager` 时，自动将自身动态库以冒号前置方式拼接在原有 `LD_PRELOAD` 之前（例如 `/ramdisk/p0916-btstack-trial/libp0916_wcp_hook.so:<原第三方仪表 .so>`），原第三方仪表扩展的 `AirPlayCopyServerInfo` / `AirPlayReceiverSessionSetup` 等符号自动向后透传，零覆盖。
2. **副屏地图视频流透明中继（`type=111`）**
   - 无线层将加密副屏视频流解密并按原厂裸帧格式回环转发至仪表侧渲染管线，与有线路径保持等价。
3. **本地 `CarplayBus` + QNX PPS 无线元数据桥接**
   - 无线层复用标准 AirPlay 控制通道解析无线 iAP2 消息，向 `127.0.0.1:19810`（`CPHB`）与 `/ramdisk/pps/iap2/*` 推送曲目/进度、专辑封面、信号格、3D RGI 转向箭头、通话状态与动态时区。
4. **生命周期钩子目录 `hooks.d/*.sh`（`v1.0.0` 新增）**
   - 后台守护脚本 `wcp_daemon.sh` 保留现有 `chefranov` / `top11r` 默认渲染守护拉起行为不变（**目录为空时 100% 零侵入**）；
   - 同时在三个生命周期边沿按字典序非阻塞扫描并执行：
     - `/mnt/app/mhi2_wcp/hooks.d/*.sh`（只读内置目录）
     - `/mnt/ota/mhi2_wcp/hooks.d/*.sh`（用户/第三方可写扩展目录）

---

## 二、`hooks.d/` 事件时机与环境变量

| 事件名（`$1` / `$WCP_EVENT`） | 触发时机 | 典型用途 |
| :--- | :--- | :--- |
| **`boot`** | `wcp_daemon.sh` 冷启动初始化完成后触发一次 | 启动常驻型辅助进程（如触控板光标、独立封面拉取进程） |
| **`session_start`** | 无线 CarPlay 会话就绪（`wcp_server.ready` 从无到有） | 按需拉起仪表副屏渲染器（如 `vc_render`） |
| **`session_stop`** | 无线 CarPlay 会话结束（`wcp_server.ready` 移除） | 清理会话态临时节点或通知渲染器复位 |

每个钩子脚本均以非阻塞后台方式执行：

```sh
/bin/sh "$hook_script" "$event" </dev/null >>"$WCP_RAM_DIR/hooks.log" 2>&1 &
```

调用时自动导出以下只读环境变量：
- `WCP_EVENT`：当前事件名（`boot`、`session_start` 或 `session_stop`）
- `WCP_RAM_DIR`：内存运行目录（`/ramdisk/p0916-btstack-trial`）
- `WCP_APP_DIR`：只读程序目录（`/mnt/app/mhi2_wcp`）
- `WCP_OTA_DIR`：持久状态目录（`/mnt/ota/mhi2_wcp`）

---

## 三、编写规范与极简示例（QNX 6.5 POSIX `sh`）

- **单脚本异常隔离**：因采用后台独立子 shell 执行，单个脚本退出非零不会阻塞或拉挂 `wcp_daemon.sh` 主循环；但仍请避免死循环或高 CPU 轮询。
- **严格遵守 QNX 6.5 POSIX `sh`**：禁用 bash 扩展（`[[ ]]`、`local`、`function`、`source`），禁用车机缺失命令（`printf`、`date`、`tr`、`pgrep`/`pkill`、`mktemp`、`stat`、`timeout` 等）。
- **脱敏日志导出**：`$WCP_RAM_DIR/hooks.log` 若非空，执行 GEM `Export RAM Logs to SD Card` 时会自动过滤敏感关键字后随包导出为 `MHI2_WCP_LOGS/export-XX/hooks.log`，便于排障。

```sh
#!/bin/sh
# 示例：/mnt/ota/mhi2_wcp/hooks.d/50-my-vc-render.sh
case "$1" in
    session_start)
        [ -x /mnt/app/my_vc/vc_render ] && /mnt/app/my_vc/vc_render >/dev/null 2>&1 &
        ;;
    session_stop)
        echo "my-vc: session stopped"
        ;;
esac
exit 0
```
