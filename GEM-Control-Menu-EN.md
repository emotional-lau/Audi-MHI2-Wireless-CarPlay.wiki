# GEM Green Engineering Menu Control Page

**English** | [简体中文](GEM-Control-Menu)

> [!WARNING]
> **Free & Open Source Notice / Disclaimer & Assumption of Risk**
>
> - **This project is 100% Free & Open Source Software under GNU GPLv3. The author has NEVER authorized any paid bundle, SD card pack, or paid flashing service — Do not pay for this!**
> - This project and its documentation are provided under **GNU GPLv3** "AS IS", without warranty of any kind, for automotive QNX and wireless CarPlay technical research. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, using, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

> [!IMPORTANT]
> **Current Release Status: `v0.1.0-beta.2` Published**
>
> - The standalone GEM control page is available with **`v0.1.0-beta.2`** (primary verified target CN **`MHI2_CN_AU37x_P0916`**, plus offline byte-identical sibling **`MHI2_CN_AU37x_P1003`** allowlisted; other firmwares have no ETA — community Forks/PRs are welcome).
> - Deployed at `/mnt/app/eso/hmi/engdefs/y_p0916_wcp.esd`, this page remains **accessible directly from the Green Engineering Menu even with the SD card removed**, without altering stock `.esd` files or M.I.B. folders.

---

## 1. Opening the Control Page

After installation and an MMI reboot, open the Green Engineering Menu (GEM) and select **`=>P0916_WCP<=`** from the top-level menu list (no SD card is needed except when exporting logs).

---

## 2. Five Menu Actions

| Menu Item | Script Path | Behavior |
| :--- | :--- | :--- |
| **`Show Wireless CarPlay Status`** | `/mnt/app/p0916_wcp/gem/status.sh` | Read-only live diagnostic overview |
| **`Enable Wireless CarPlay (Reboot to apply)`** | `/mnt/app/p0916_wcp/gem/enable.sh` | Removes the `disabled` flag so wireless auto-start resumes after reboot |
| **`Disable Wireless CarPlay / Stock Wired (Reboot)`** | `/mnt/app/p0916_wcp/gem/disable.sh` | Writes `/mnt/ota/p0916_wcp/disabled` so **all three service wrappers (`btstack`, `smartphone_integrator`, and `connectionmanager`) fall back to their stock `.orig` binaries on reboot** for pure stock wired mode |
| **`Export RAM Logs to SD Card`** | `/mnt/app/p0916_wcp/gem/export_logs.sh` | Copies all 8 sanitized runtime logs plus system/Wi‑Fi/PF diagnostics from `/ramdisk` to `<SD>/P0916_WCP_LOGS/export-XX/` |
| **`Clear Wireless Pairing Data`** | `/mnt/app/p0916_wcp/gem/clear_pair.sh` | Separated at the bottom beneath a warning banner; clears persisted wireless HAP pairing & priority peer state (auto-saves a backup to `<SD>/P0916_WCP_PAIR_BAK/bak-XX/` if an SD card is inserted) |

---

## 3. Reading Key Outputs

### 1. Typical Healthy `Show Wireless CarPlay Status` Output
- `Free & Open Source (GPLv3)` / `Official download is free.`
- `Config switch : enabled` (or `disabled_local`)
- `SD/USB bypass : none` (shows `fs/sda0`, etc. when `p0916_wcp_disable` is present)
- `OOC startup : normal` (non-normal boots such as SWDL automatically bypass)
- `Proc btstack / smartphone_integrator / connectionmanager : running(patched)` when active, or `running(orig)` when disabled
- `Proc dio_manager / mfi_signer / altscreen_render / maneuver_render`: liveness of core and Virtual Cockpit renderers
- `Daemon : running(pid=...)`
- `Ramdisk usage : 2% (...)`: steady-state footprint is typically `~2%`
- `Pairing store : pairing_id=yes identity=yes peers=...`
- `Wi-Fi PSK src : sqlite_verified`: confirms onboard Wi‑Fi credentials passed read-only DB lookup + PBKDF2-HMAC-SHA1 cross-verification

### 2. What `Export RAM Logs to SD Card` Saves
Exports to `<SD>/P0916_WCP_LOGS/export-XX/`:
- Runtime logs: `wcp-live.log`, `wcp_receiver.log`, `si_wcp.log`, `daemon.log`, `certprep.log`, `signer.log`, `lifecycle.log`, `wrapper.log`
- `diag.txt`: `/ramdisk` usage, process table, `uaputl` AP/IE/STA status, `pfctl -sr`, `/mnt/ota/system/core` listing, and sanitized `sloginfo` tail.
- Please attach a ZIP of this exported folder when opening a GitHub Issue.

### 3. Note on `Disable` Behavior
- Selecting **`Disable Wireless CarPlay / Stock Wired (Reboot)`** and rebooting reverts all three service wrappers (`btstack`, `smartphone_integrator`, and `connectionmanager`) to their stock `.orig` binaries—yielding a clean OEM wired environment with all wireless extensions (including No-SIM suppression) inactive until re-enabled.

---

## 4. Anti-Misclick Safeguard

- To prevent accidental triggers, the GEM page intentionally omits one-tap uninstall or immediate reboot buttons;
- For complete uninstallation and SHA-1 byte-exact OEM restoration, use `ACTION.txt=RESTORE` from the release installer (see [Installation & Stock Restore](Installation-and-Uninstall-EN)).
