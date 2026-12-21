# Frequently Asked Questions (FAQ)

**English** | [简体中文](FAQ)

> [!WARNING]
> **Free & Open Source Notice / Disclaimer & Assumption of Risk**
>
> - **This project is 100% Free & Open Source Software under GNU GPLv3. The author has NEVER authorized any paid bundle, SD card pack, or paid flashing service — Do not pay for this!**
> - This project and its documentation are provided under **GNU GPLv3** "AS IS", without warranty of any kind, for automotive QNX and wireless CarPlay technical research. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, using, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

> [!IMPORTANT]
> **Current Release Status: `v0.1.0-beta.2` (Pre-release) Now Live**
>
> - The full GPLv3 source tree and latest public Pre-release **`v0.1.0-beta.2`** are now live: primary real-vehicle-verified target CN **`MHI2_CN_AU37x_P0916` (MU0916)**, plus offline byte-identical sibling **`MHI2_CN_AU37x_P1003` (MU0916)** allowlisted. Adaptation for other firmwares has no ETA; community Forks and PRs are welcome.

---

### 1. What is included in `v0.1.0-beta.2`, and are there any known low-severity issues?
- **Verified on real vehicle**: Cardless cold-boot auto-start (`/ramdisk ~2%`), native `wcp_wifi_cfg --gen-uuid` fresh-install pairing (removing `tr` and auto-cleaning orphan `identity.v1` from `beta.1`), serialized concurrent `AirPlayReceiverSessionTearDown` and `mdnsd`-down (`-65563`) dial circuit-breaker hardening, multi-iPhone scheduling with real UTF-8 device naming (`<Device Name> (WiFi)`), clean active vs. passive disconnect separation, wired-USB CarPlay priority yield without USB reset, zero-underrun separated audio (`FAAD2 2.11.4` pure-C fixed-point 48 kHz AAC-LC + 16 kHz Opus), full Virtual Cockpit suite (with `chefranov v1.1.15 ~ v1.1.17`), cardless GEM control menu (including `certprep.log` export), No-SIM popup suppression, and the zero-OEM-binary on-device patching & SHA-1 restore loop.
- **Known low-severity items**:
  1. A few third-party music apps (e.g., NetEase Cloud Music) may occasionally report zeroed total track duration on the cluster during certain packet updates, while Apple Music tracks display normally; audio playback and track skipping are unaffected.
  2. After an in-place upgrade or USB switchover, an occasional initial session drop recovers on the next dial cycle.

### 2. Is my firmware supported (`MHI2_CN_AU37x_P1003`, `MHI2_ER_*`, `MHI2_US_*`, `MHI2Q_*`, `MST2_*`, etc.)?
- **The current release targets CN `MHI2_CN_AU37x_P0916` (MU0916) and, starting with `v0.1.0-beta.2`, also allowlists sibling CN `MHI2_CN_AU37x_P1003` (MU0916)** (offline byte-for-byte verification confirmed all 5 core OEM binaries and factory dependencies match `P0916` 100%, and strict 3-ELF SHA-1 locks remain enforced; not yet real-vehicle tested by the author — create a full M.I.B. backup first and feedback is welcome).
- Offline read-only feasibility assessments were completed for EU `MHI2_ER_AU37x_P5089` (MU1326) and `MHI2_ER_AUG22_K3346 / K3344` (MU1438) without starting porting; **adaptation for all other classic Tegra `MHI2_*` firmwares has no ETA—community Forks and PRs under GPLv3 are welcome.**
- Qualcomm `MHI2Q_*`, `MHIG_*`, `MST2_*`, and `MH2P_*` use different hardware/software architectures and are **not supported**.

### 3. Are OEM wired USB CarPlay and OEM Bluetooth preserved?
Yes, 100%. Wireless CarPlay attaches as a separate virtual device inside System Integrator and gracefully releases Classic Bluetooth once wireless Wi‑Fi CarPlay starts, leaving OEM Bluetooth audio (A2DP) and telephony (HFP) intact. **Plugging in a wired USB CarPlay cable while wireless is running automatically yields wireless without resetting USB and resumes wireless after unplug debounce.** Disabling wireless mode in GEM also restores pure stock wired behavior.

### 4. Is `chefranov/mhi2-au37x-carplay` required?
It is not strictly required for center-display wireless CarPlay, audio, or No-SIM suppression, but **`chefranov/mhi2-au37x-carplay` `v1.1.15 ~ v1.1.17` is strongly recommended** to unlock the full wireless Virtual Cockpit experience (cluster map, RGI maneuver cards, Now Playing + 1 Hz progress, cover art, signal bars, and bidirectional cluster call controls). **Note**: `chefranov v1.2.x` and newer include experimental built-in native wireless CarPlay that overlaps with this project and has not been verified for coexistence—when pairing with this project, please stay on `v1.1.15 ~ v1.1.17` and do not enable both wireless CarPlay implementations together (choose one).

### 5. Does this modify OEM Wi‑Fi drivers or block SWDL firmware updates?
No. Stock Marvell Wi‑Fi drivers, `/mnt/system`, `/etc/pf.conf`, and system boot managers remain untouched. Additionally, all wrappers inspect `/dev/ooc/startup` at launch and automatically bypass all extensions whenever the unit boots outside `normal` mode (such as SWDL flashing).

### 6. Can it be completely uninstalled back to OEM stock?
Yes. Running `ACTION.txt=RESTORE` restores all three original OEM service binaries byte-for-byte with SHA-1 verification in reverse order and removes `/mnt/app/p0916_wcp`, `/mnt/ota/p0916_wcp`, and `y_p0916_wcp.esd` after reboot (remembered Wi‑Fi device entries in MMI Connection Manager may persist and are cleanly reused without duplicates on reinstall).

### 7. Can this be sold or bundled commercially? (GNU GPLv3 Notice)
**The author has NEVER authorized any paid bundle, SD card pack, or paid flashing service — Do not pay for this.** All first-party code and scripts are Free & Open Source Software licensed under **GNU GPLv3** (incorporating compliant third-party codecs `FAAD2` `GPL-2.0-or-later` and `libopus` `BSD-3-Clause`; see [LICENSE](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/blob/main/LICENSE) and [THIRD_PARTY_NOTICES.txt](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/blob/main/THIRD_PARTY_NOTICES.txt)). Any redistribution must strictly comply with GNU GPLv3: preserve all copyright and license notices, provide complete corresponding source code to recipients, and never redistribute closed-source binaries or misrepresent official endorsement.

### 8. How do I troubleshoot a failed connection or switching between iPhones?
1. Make sure the head unit's **onboard Wi‑Fi AP is enabled** (when the AP is off, the daemon waits silently and starts automatically once enabled).
2. Open GEM `=>P0916_WCP<= -> Show Wireless CarPlay Status` and verify `Config switch : enabled`, `Proc ... : running(patched)`, `Daemon : running`, and `Wi-Fi PSK src : sqlite_verified`.
3. If you previously unchecked the wireless device in MMI Connection Manager, re-check it to reconnect immediately. When multiple bonded iPhones are in range, the last connected iPhone is prioritized with a 12-second grace fallback to other bonded iPhones.

### 9. What if an upgrade fails or I need an emergency bypass without entering GEM?
- In-place upgrades snapshot `.prev` and roll back automatically via `trap` on any error;
- At any time, placing an empty file named **`p0916_wcp_disable`** on the root of any FAT32 SD card or USB drive and rebooting immediately bypasses all extensions back to the stock `.orig` binaries.

### 10. How should I attach logs when reporting a bug?
- Export sanitized diagnostics using GEM `Export RAM Logs to SD Card` (or create `P0916_WCP_DUMP.TXT` on SD root and run `M.I.B. -> Run Custom Script`) and attach the zipped `P0916_WCP_LOGS/` folder (including `certprep.log` and `diag.txt`) or `P0916_DIAG/wcp-ram-dump-XX.txt` to [GitHub Issues](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/issues).
- **Never upload OEM EEPROM, FEC, persistent-partition backups, or personal identifiers in public issues.**
