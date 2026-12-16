# Frequently Asked Questions (FAQ)

**English** | [简体中文](FAQ)

> [!WARNING]
> **Disclaimer & Assumption of Risk**
>
> This project and its documentation are provided strictly for personal, non-commercial technical study and research, "AS IS" without warranty of any kind. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

> [!IMPORTANT]
> **Release Status Notice**
>
> End-to-end real-vehicle testing was completed on **December 6–7, 2026**, and the zero-OEM-binary on-device patching installer passed closed-loop vehicle verification on **December 16, 2026**; **the next update will publish the first public `Pre-release` targeting CN `MHI2_CN_AU37x_P0916`, while adaptation for other firmwares remains TBD (no ETA).**

---

### 1. If end-to-end real-vehicle testing was already completed, why isn't a release published yet?
Core wireless CarPlay, cardless cold-boot auto-start, the full Virtual Cockpit integration suite, and multi-device generalization passed real-vehicle testing on December 6–7, 2026, followed by a 3 h 23 m continuous full-load drive test, multi-cycle deep-sleep zero-core-dump Bluetooth shutdown regressions, `512 KiB` bounded log rotation/rollup, December 15 edge-case verification (real UTF-8 peer naming, active vs. passive disconnect separation, and wired-USB priority yield), and **December 16 closed-loop real-vehicle verification of the zero-OEM-binary on-device patching installer and standalone MFi helpers** (covering in-place upgrade, SHA-1 stock restore, fresh install from stock, and cardless cold-boot auto-start). Only final third-party audio codec license compliance, third-party notices, and automated release verification checks remain, and **the next update will publish the first public `Pre-release` strictly locked to CN `P0916` stock SHA-1 hashes**.

### 2. Is my firmware supported (`MHI2_ER_*`, `MHI2_US_*`, `MHI2Q_*`, `MST2_*`, etc.)?
- **The current release only targets CN `MHI2_CN_AU37x_P0916` (MU0916).**
- Offline read-only feasibility assessments have been completed for EU `MHI2_ER_AU37x_P5089` (MU1326) and `MHI2_ER_AUG22_K3346 / K3344` (MU1438) without starting porting; **adaptation for all other classic Tegra `MHI2_*` firmwares remains TBD (no ETA).**
- Qualcomm `MHI2Q_*`, `MHIG_*`, `MST2_*`, and `MH2P_*` use different hardware/software architectures and are **not supported**.

### 3. Are OEM wired USB CarPlay and OEM Bluetooth preserved?
Yes, 100%. Wireless CarPlay attaches as a separate virtual device inside System Integrator and gracefully releases Classic Bluetooth once wireless Wi‑Fi CarPlay starts, leaving OEM Bluetooth audio (A2DP) and telephony (HFP) intact.

### 4. Is `chefranov/mhi2-au37x-carplay` required?
It is not strictly required for center-display wireless CarPlay, audio, or No-SIM suppression, but **`chefranov/mhi2-au37x-carplay >= v1.1.15` is strongly recommended** to unlock the full wireless Virtual Cockpit experience (cluster map, RGI maneuver cards, Now Playing + 1 Hz progress, cover art, signal bars, and bidirectional cluster call controls).

### 5. Does this modify OEM Wi‑Fi drivers or block SWDL firmware updates?
No. Stock Marvell Wi‑Fi drivers, `/mnt/system`, `/etc/pf.conf`, and system boot managers remain untouched. Additionally, all wrappers inspect `/dev/ooc/startup` at launch and automatically bypass all extensions whenever the unit boots outside `normal` mode (such as SWDL flashing).

### 6. Can it be completely uninstalled back to OEM stock?
Yes. The `RESTORE` flow restores all three original OEM service binaries byte-for-byte with SHA-1 verification in reverse order and removes both isolated project directories and the standalone GEM menu entry after reboot (remembered Wi‑Fi device entries in MMI Connection Manager may persist and are cleanly reused without duplicates on reinstall).

### 7. Can this be used for paid coding/installation services or commercial bundles?
**No.** All copyrights belong exclusively to `@emotional-lau`. Viewing and discussion are strictly for personal, non-commercial study and research; any unauthorized commercial use, paid installation, or reselling is strictly prohibited. See [LICENSE](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/blob/main/LICENSE).
