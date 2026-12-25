# Third-Party VC Hooks Convention (`hooks.d/`)

**English** | [简体中文](Third-Party-VC-Hooks)

This page defines the stable integration contract between **MHI2 Wireless CarPlay (`v1.0.0+`)** and third-party Audi Virtual Cockpit cluster mods (such as `chefranov/mhi2-au37x-carplay`, `top11r/mhi2-aug22-carplay`, `mhi2-k3346-carplay-vc`, `57Q`, `cursor_sup.sh`, `vc_render`, etc.) without modifying wireless core binaries.

---

## 1. Four-Layer Integration Contract

1. **Chained `LD_PRELOAD` Prepending (`smartphone_integrator`)**
   - When launching `dio_manager`, the wireless layer prepends its hook library before any pre-existing `LD_PRELOAD` entries (`/ramdisk/p0916-btstack-trial/libp0916_wcp_hook.so:<third-party-vc.so>`), transparently chaining `AirPlayCopyServerInfo`, `AirPlayReceiverSessionSetup`, and related symbols.
2. **Secondary Cluster Video Relay (`type=111`)**
   - Decrypts and loops back the wireless secondary map stream in stock raw frame format to the cluster renderer.
3. **Local `CarplayBus` + QNX PPS Metadata Bridge**
   - Extracts wireless iAP2 messages over the standard AirPlay control channel and publishes Now Playing / 1 Hz progress, album cover art, signal bars, 3D RGI maneuver cards, telephony controls, and dynamic timezone to `127.0.0.1:19810` (`CPHB`) and `/ramdisk/pps/iap2/*`.
4. **Non-Blocking Lifecycle Hooks (`hooks.d/*.sh`, new in `v1.0.0`)**
   - `wcp_daemon.sh` preserves its built-in `chefranov` / `top11r` renderer supervision unchanged (**100% zero overhead when no hook scripts exist**);
   - On three lifecycle edges, it scans and dispatches in lexicographical order:
     - `/mnt/app/mhi2_wcp/hooks.d/*.sh` (read-only built-in directory)
     - `/mnt/ota/mhi2_wcp/hooks.d/*.sh` (persistent user/third-party directory)

---

## 2. Events & Exported Environment Variables

| Event (`$1` / `$WCP_EVENT`) | Trigger Edge | Typical Use |
| :--- | :--- | :--- |
| **`boot`** | Once after `wcp_daemon.sh` finishes cold-boot init | Launch persistent helpers (e.g., touchpad cursor or cover-art daemon) |
| **`session_start`** | Wireless CarPlay session becomes ready (`wcp_server.ready` created) | Start on-demand cluster renderers (e.g., `vc_render`) |
| **`session_stop`** | Wireless CarPlay session ends (`wcp_server.ready` removed) | Clean up session state or notify renderer reset |

Each script is invoked non-blockingly in the background:

```sh
/bin/sh "$hook_script" "$event" </dev/null >>"$WCP_RAM_DIR/hooks.log" 2>&1 &
```

Read-only environment variables exported to each hook:
- `WCP_EVENT`: Event name (`boot`, `session_start`, or `session_stop`)
- `WCP_RAM_DIR`: RAM runtime directory (`/ramdisk/p0916-btstack-trial`)
- `WCP_APP_DIR`: Read-only app directory (`/mnt/app/mhi2_wcp`)
- `WCP_OTA_DIR`: Persistent state directory (`/mnt/ota/mhi2_wcp`)

---

## 3. Authoring Guidelines & Minimal Example (QNX 6.5 POSIX `sh`)

- **Fault isolation**: Because each hook runs asynchronously in its own subshell, a failing script never blocks or crashes `wcp_daemon.sh`; still avoid busy-wait loops.
- **Strict QNX 6.5 POSIX `sh`**: Avoid bashisms (`[[ ]]`, `local`, `function`, `source`) and commands missing on QNX 6.5 MMX (`printf`, `date`, `tr`, `pgrep`/`pkill`, `mktemp`, `stat`, `timeout`).
- **Sanitized log export**: If `$WCP_RAM_DIR/hooks.log` is non-empty, GEM `Export RAM Logs to SD Card` automatically scrubs sensitive patterns and exports it to `MHI2_WCP_LOGS/export-XX/hooks.log`.

```sh
#!/bin/sh
# Example: /mnt/ota/mhi2_wcp/hooks.d/50-my-vc-render.sh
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
