# Installation & OEM Stock Restore Guide

**English** | [简体中文](Installation-and-Uninstall)

> [!WARNING]
> **Free & Open Source Notice / Disclaimer & Assumption of Risk**
>
> - **This project is 100% Free & Open Source Software under GNU GPLv3. The author has NEVER authorized any paid bundle, SD card pack, or paid flashing service — Do not pay for this!**
> - This project and its documentation are provided under **GNU GPLv3** "AS IS", without warranty of any kind, for automotive QNX and wireless CarPlay technical research. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, using, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

> [!IMPORTANT]
> **Current Release: `v0.1.0-beta.1` (Pre-release)**
>
> - **Target firmware lock**: Strictly targets CN Audi classic Harman MHI2 (NVIDIA Tegra, QNX 6.5 ARM32) **`MHI2_CN_AU37x_P0916` (MU0916)**. The installer checks both `CachedTrain.txt` and all three stock OEM ELF SHA-1 hashes and refuses any non-matching firmware.
> - **Maintenance scope**: Only CN `MHI2_CN_AU37x_P0916` is maintained by the author; other classic MHI2 firmwares have no ETA (community Forks and PRs are welcome).
> - **Zero OEM binaries distributed**: The release archive contains zero modified Audi/Harman OEM binaries; targets are synthesized locally on the head unit by `wcp_patch` after verifying stock SHA-1 hashes (verified end-to-end on real vehicle on December 16, 2026).

---

## 1. Download & Integrity Verification

Download the official pre-release from GitHub Releases: **[`v0.1.0-beta.1`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v0.1.0-beta.1)**

| Artifact | Size | Checksum |
| :--- | :--- | :--- |
| `P0916-Native-Wireless-CarPlay-v0.1.0-beta.1.zip` | `427,035 B` | **ZIP SHA-256**: `ffe1d371c7a1c4bb80ad6118572464d1f786a4cd32cdac6f6ebfdb9d9351d4b4` |
| `P0916-Native-Wireless-CarPlay-v0.1.0-beta.1.zip.sha256` | — | Matches the ZIP SHA-256 above |
| Bundled `mod/wcp_p0916/manifest.txt` (19 entries) | — | **Manifest SHA-1**: `341f37aa268ace963996aa51fa33670fb1619d59` |

Verify the download and all 27 extracted payload/doc files before copying to your SD card:

```powershell
# Windows PowerShell
Get-FileHash -Algorithm SHA256 .\P0916-Native-Wireless-CarPlay-v0.1.0-beta.1.zip
```

```sh
# macOS / Linux inside the extracted release folder
sha256sum -c SHA256SUMS.txt
```

---

## 2. Preparation

1. **Check prerequisites**: Confirm all requirements in [Compatibility & Prerequisites](Compatibility-EN) (factory Wi‑Fi AP `uap0`, active OEM wired CarPlay, M.I.B. installed, iPhone paired over OEM Classic Bluetooth; `chefranov/mhi2-au37x-carplay >= v1.1.15` is optional but recommended for full Virtual Cockpit integration).
2. **Create a full M.I.B. OEM backup** and keep it safely stored off-car.
3. **Prepare a FAT32 SD card**:
   - If your SD card already has a `mod/custom.sh` from another tool, back it up first.
   - Copy **`mod/custom.sh`** and **`mod/wcp_p0916/`** from the extracted archive into the `mod/` folder on the root of your SD card:

```text
<SD Root>/
└── mod/
    ├── custom.sh
    └── wcp_p0916/
        ├── ACTION.txt          # Defaults to read-only CHECK
        ├── manifest.txt
        ├── wcp_installer.sh
        ├── tools/wcp_patch
        ├── payload/
        ├── wrappers/
        ├── runtime/
        └── gem/
```

---

## 3. Standard Installation via M.I.B. Green Menu

> [!TIP]
> The release archive sets `mod/wcp_p0916/ACTION.txt` to read-only **`CHECK`** by default so running it the first time makes zero flash changes.

### 1. Read-Only Pre-Flight Check (`CHECK`)
1. Insert the SD card into **SD1**, open the Engineering Menu, and run **`M.I.B. -> Run Custom Script`**.
2. Wait for completion and verify the output shows:
   - `Firmware train lock : PASS (...)`
   - `Install state : stock` (fresh install) or `installed` (in-place upgrade)
   - `Package files : PASS`
   - `P0916 CHECK: PASS`
3. The check also logs `chefranov/mhi2-au37x-carplay` coexistence status (`libcarplay_hook.so` / `coverart_hook.jar`) and writes a sanitized log to `P0916_DIAG/wcp-installer-XX.log`. Do not proceed if `CHECK` reports an `ERROR`.

### 2. On-Device Patching & Installation (`INSTALL`)
1. Edit `mod/wcp_p0916/ACTION.txt` on the SD card and change the first line from `CHECK` to **`INSTALL`** (plain LF text).
2. Re-insert into SD1 and run **`M.I.B. -> Run Custom Script`** again.
3. The transactional installer performs:
   - Fresh install: saves SHA-1 verified stock backups of the three OEM executables to SD **`P0916_WCP_BACKUP/stock/`**;
   - Remounts `/mnt/app` read-write, verifies stock SHA-1 hashes, patches targets locally into a staging folder using `wcp_patch`, and re-verifies target SHA-1 hashes;
   - Installs `/mnt/app/p0916_wcp/`, the three minimal service wrappers (preserving `.orig` stock binaries), and the standalone GEM menu entry `/mnt/app/eso/hmi/engdefs/y_p0916_wcp.esd`;
   - **In-place upgrade**: preserves existing `.orig` baselines and `/mnt/ota/p0916_wcp/pair/` pairing data while atomically updating binaries and scripts (protected by a `.prev` rollback snapshot);
   - Syncs and restores `/mnt/app` back to read-only.
4. Confirm **`P0916 INSTALL: PASS (reboot MMI to start Wireless CarPlay).`**.

### 3. Remove SD Card & Reboot MMI
1. Eject the SD card and perform an MMI reboot.
2. Make sure the head unit's onboard Wi‑Fi AP is enabled. Bonded iPhones will automatically complete Bluetooth iAP2 authentication and Wi‑Fi handover ~10–15 seconds after cold boot without the SD card inserted.
3. **Daily note**: If you plug in a wired USB CarPlay cable while wireless CarPlay is active, the wireless virtual device yields cleanly without resetting USB and automatically resumes wireless after unplug debounce.

---

## 4. Optional: SSH CLI Execution

If SSH is available, you can invoke the exact same installer directly from QNX shell while the SD card is inserted:

```sh
# 1) Read-only check
/bin/sh /fs/sda0/mod/wcp_p0916/wcp_installer.sh check --pkg-dir /fs/sda0/mod/wcp_p0916 --sd-dir /fs/sda0

# 2) Install or in-place upgrade
/bin/sh /fs/sda0/mod/wcp_p0916/wcp_installer.sh install --pkg-dir /fs/sda0/mod/wcp_p0916 --sd-dir /fs/sda0

# 3) Inspect install & coexistence state
/bin/sh /fs/sda0/mod/wcp_p0916/wcp_installer.sh status --pkg-dir /fs/sda0/mod/wcp_p0916 --sd-dir /fs/sda0

# 4) Restore OEM binaries and remove owned files
/bin/sh /fs/sda0/mod/wcp_p0916/wcp_installer.sh restore --pkg-dir /fs/sda0/mod/wcp_p0916 --sd-dir /fs/sda0
```

---

## 5. Fail-Safe Bypass, OEM Restore (`RESTORE`) & Emergency Dump

### 1. Zero-Flash Fail-Safe Bypass
- Place an empty file named **`p0916_wcp_disable`** (or uppercase) on the root of any FAT32 SD card or USB drive and reboot the MMI: all three service wrappers immediately bypass extensions and `exec` the stock `.orig` binaries;
- Whenever the unit boots outside `normal` mode (such as **SWDL** firmware flashing), all wrappers bypass automatically.

### 2. SHA-1 Byte-Exact OEM Restore & Cleanup (`RESTORE`)
To uninstall completely back to stock binaries:
1. Change the first line of `mod/wcp_p0916/ACTION.txt` on the SD card to **`RESTORE`**;
2. Run **`M.I.B. -> Run Custom Script`** in SD1;
3. The installer verifies `.orig` (or SD `P0916_WCP_BACKUP/stock/`) SHA-1 hashes, atomically restores `connectionmanager`, `smartphone_integrator`, and `btstack` in reverse order, removes `.orig` backups, stops the daemon, cleans `/ramdisk` files and the allocated Wi‑Fi Vendor IE slot, restores firewall rules, and deletes `y_p0916_wcp.esd`, `/mnt/app/p0916_wcp`, and `/mnt/ota/p0916_wcp`;
4. Confirm **`P0916 RESTORE: PASS (stock programs restored, reboot MMI).`**, remove the SD card, and reboot the MMI.

> [!NOTE]
> `RESTORE` restores all three OEM service binaries byte-for-byte and removes all owned directories and the GEM menu entry; previously remembered Wi‑Fi device entries inside MMI Connection Manager may persist, do not affect OEM behavior, and are cleanly reused without duplicates if you reinstall later.

### 3. Emergency RAM Diagnostic Dump (`DUMP`)
- Create an empty file **`P0916_WCP_DUMP.TXT`** on the SD card root (or set `ACTION.txt` to `DUMP`) and run `M.I.B. -> Run Custom Script` to generate a sanitized snapshot at **`P0916_DIAG/wcp-ram-dump-XX.txt`** (capturing `/ramdisk` state, process list, Wi‑Fi/PF state, all 8 runtime logs including `certprep.log`, and filtered `sloginfo`).

> [!NOTE]
> See [GEM Control Menu](GEM-Control-Menu-EN) for cardless GEM controls and [Auto-Start & Stock Restore](Auto-Start-and-Clean-Restore-EN) for architectural safeguards.
