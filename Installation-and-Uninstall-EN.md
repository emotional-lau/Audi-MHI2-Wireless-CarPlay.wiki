# Installation & OEM Stock Restore Guide (Opening with Next Update)

**English** | [简体中文](Installation-and-Uninstall)

> [!WARNING]
> **Disclaimer & Assumption of Risk**
>
> This project and its documentation are provided strictly for personal, non-commercial technical study and research, "AS IS" without warranty of any kind. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

> [!IMPORTANT]
> **Release Status Notice**
>
> - Overall end-to-end real-vehicle testing was completed on **December 6–7, 2026**, and the **zero-OEM-binary on-device patching installer** passed closed-loop real-vehicle verification on **December 16, 2026**.
> - **The next update will publish the first public `Pre-release` for CN `MHI2_CN_AU37x_P0916`** (only final third-party audio codec license compliance and release packaging checks remain; adaptation for other firmwares is TBD with no ETA).
> - This page will be expanded with download hashes and step-by-step instructions alongside the `P0916 Pre-release` in the next update.

---

## Planned Workflow Outline

Once published, the release will share one unified engine across **M.I.B. `Run Custom Script`** and **SSH CLI**:

1. **Stock M.I.B. Backup**: Back up the stock unit using M.I.B. before making any modifications (see [Compatibility](Compatibility-EN));
2. **Read-Only Pre-Flight Check (`CHECK`)**: Verifies firmware train (`MHI2_CN_AU37x_P0916`), partition free space, stock baseline hashes, and coexistence status with [chefranov/mhi2-au37x-carplay](https://github.com/chefranov/mhi2-au37x-carplay);
3. **On-Device Patching & Install (`INSTALL`)**: Verifies stock ELF SHA-1 hashes directly on the head unit, patches targets locally with zero OEM binaries distributed, saves snapshots and `.orig` backups, installs atomically, and restores original partition mount flags;
4. **Cardless Cold-Boot Auto-Start**: Remove the SD card after installation—wireless CarPlay starts automatically at boot and connects to bonded iPhones;
5. **SHA-1 Byte-Exact OEM Restore & Owned-File Cleanup (`RESTORE`)**: Restores the three stock service executables by SHA-1 in reverse order and removes all isolated project directories and the GEM menu entry (remembered device entries in MMI Connection Manager may persist and are cleanly reused on reinstall).

> For full architectural details, see [Auto-Start & Clean Restore](Auto-Start-and-Clean-Restore-EN).
