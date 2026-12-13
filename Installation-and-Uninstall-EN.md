# Installation & Byte-Exact Uninstall Guide (Coming Soon)

**English** | [简体中文](Installation-and-Uninstall)

> [!WARNING]
> **Disclaimer & Assumption of Risk**
>
> This project and its documentation are provided strictly for personal, non-commercial technical study and research, "AS IS" without warranty of any kind. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

> [!IMPORTANT]
> **Release Status Notice**
>
> - Overall end-to-end real-vehicle testing was completed on **December 6–7, 2026**; **releases are still under testing and refinement and are not yet published.**
> - **The current release only targets CN `MHI2_CN_AU37x_P0916`; adaptation for other firmwares is TBD (no ETA).**
> - This page reserves the structure for the full end-user installation manual once the release is published.

---

## Planned Workflow Outline

Once published, the release will share one unified engine across **M.I.B. `Run Custom Script`** and **SSH CLI**:

1. **Stock M.I.B. Backup**: Back up the stock unit using M.I.B. before making any modifications (see [Compatibility](Compatibility-EN));
2. **Read-Only Pre-Flight Check (`CHECK`)**: Verifies firmware train (`MHI2_CN_AU37x_P0916`), partition free space, stock baseline hashes, and coexistence status with [chefranov/mhi2-au37x-carplay](https://github.com/chefranov/mhi2-au37x-carplay);
3. **On-Device Patching & Install (`INSTALL`)**: Verifies stock ELF SHA-1 hashes directly on the head unit, patches targets locally with zero OEM binaries distributed, saves snapshots and `.orig` backups, installs atomically, and restores original partition mount flags;
4. **Cardless Cold-Boot Auto-Start**: Remove the SD card after installation—wireless CarPlay starts automatically at boot and connects to bonded iPhones;
5. **100% Byte-Exact Clean Restore (`RESTORE`)**: Restores stock executables by SHA-1 in reverse order and removes all isolated directories and the GEM menu entry with zero residue.

> For full architectural details, see [Auto-Start & Clean Restore](Auto-Start-and-Clean-Restore-EN).
