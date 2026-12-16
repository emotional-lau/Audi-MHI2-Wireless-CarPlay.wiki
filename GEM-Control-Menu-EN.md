# GEM Green Engineering Menu Control Page (Opening with Next Update)

**English** | [简体中文](GEM-Control-Menu)

> [!WARNING]
> **Disclaimer & Assumption of Risk**
>
> This project and its documentation are provided strictly for personal, non-commercial technical study and research, "AS IS" without warranty of any kind. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

> [!IMPORTANT]
> **Release Status Notice**
>
> - The standalone GEM control page was verified on real hardware on **December 6, 2026**, and the zero-OEM-binary on-device installer passed closed-loop vehicle verification on **December 16, 2026**; **the next update will publish the first public `Pre-release` for CN `MHI2_CN_AU37x_P0916`.**
> - **This upcoming pre-release only targets CN `MHI2_CN_AU37x_P0916`; adaptation for other firmwares is TBD (no ETA).**

---

## Implemented Menu Capabilities

Deployed as a single standalone `.esd` entry alongside existing engineering menus, this page remains **accessible even with the SD card removed**, without modifying stock `.esd` files or polluting M.I.B. folders. It provides four controls:

| Menu Action | Description |
| :--- | :--- |
| **1. Status Overview** | Displays current wireless CarPlay enable state, core daemon/service health, connection flags, and live `/ramdisk` usage |
| **2. Enable / Disable Wireless CarPlay** | Separate idempotent actions toggling wireless auto-start vs. stock wired mode (preserving No-SIM popup suppression when disabled) |
| **3. Export Sanitized Logs** | Copies runtime diagnostic logs from `/ramdisk` to an inserted SD card with one tap |
| **4. Clear Wireless Pairing** | Separated at the bottom of the page; clears persisted wireless HAP pairing and priority peer records while saving a timestamped backup if an SD card is present |

> To prevent accidental triggers, the GEM page intentionally omits one-tap uninstall or immediate reboot buttons; full uninstallation uses the installer's `RESTORE` flow.
