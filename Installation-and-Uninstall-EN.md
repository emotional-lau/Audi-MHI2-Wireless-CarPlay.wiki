# Installation & OEM Stock Restore Guide

**English** | [简体中文](Installation-and-Uninstall)

> [!WARNING]
> **Free & Open Source Notice / Disclaimer & Assumption of Risk**
>
> - **This project is 100% Free & Open Source Software under GNU GPLv3. The author has NEVER authorized any paid bundle, SD card pack, or paid flashing service — Do not pay for this!**
> - This project and its documentation are provided under **GNU GPLv3** "AS IS", without warranty of any kind, for automotive QNX and wireless CarPlay technical research. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, using, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

> [!IMPORTANT]
> **Current Release: Official `v1.0.0` (CN Multi-Firmware Debut)**
>
> - **Supported targets & locks**: Officially supports CN **`MHI2_CN_AU37x_P0916` (MU0916)** (plus byte-identical sibling **`MHI2_CN_AU37x_P1003`**) and CN **`MHI2_CN_AUG22_K0730` (MU0729 / `052PROD`)**. The installer strictly checks both the `CachedTrain.txt` allowlist and all three stock OEM ELF SHA-1 hashes, refusing any non-matching firmware.
> - **Roadmap**: EU firmwares (`AU57x K3663`, `AUG22 K3344/K3346`) and CN `AU57x K1006_2` will be added in future official releases after testing completes, along with single-package multi-firmware support (subject to practical evaluation).
> - **Zero OEM binaries distributed**: Release archives contain zero modified Audi/Harman OEM binaries; targets are synthesized locally on the head unit by `wcp_patch` after verifying stock SHA-1 hashes.

---

## 1. Download & Integrity Verification

Download the official release from GitHub Releases: **[`v1.0.0`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v1.0.0)** (pick the package matching your firmware)

| Target Firmware | Artifact | Size | ZIP SHA-256 / Manifest SHA-1 |
| :--- | :--- | :--- | :--- |
| **`MHI2_CN_AU37x_P0916` / `P1003`** (MU0916) | `MHI2-Wireless-CarPlay-v1.0.0-P0916-P1003.zip` | `432,458 B` | **ZIP SHA-256**: `2c2086fa6bbec2b1e2fa5ddda49bec605bf9efbf5404183ff87a605c455f9829`<br>**Manifest SHA-1**: `d18f3d91450fde6de1270cdca22b81e13878457a` |
| **`MHI2_CN_AUG22_K0730`** (MU0729 / `052PROD`) | `MHI2-Wireless-CarPlay-v1.0.0-K0730-052PROD.zip` | `432,471 B` | **ZIP SHA-256**: `6a422d055b2a1202b60fe8decfa0263d081903d5da52872b6c611fd0ea8edb33`<br>**Manifest SHA-1**: `a9f52f1ef7e2d8fe7fb73322ed94f8df5af3b7b5` |

Verify the download and all 27 extracted payload/doc files before copying to your SD card:

```powershell
# Windows PowerShell (replace filename for your target)
Get-FileHash -Algorithm SHA256 .\MHI2-Wireless-CarPlay-v1.0.0-P0916-P1003.zip
```

```sh
# macOS / Linux inside the extracted release folder
sha256sum -c SHA256SUMS.txt
```

---

## 2. Preparation

1. **Check prerequisites**: Confirm all requirements in [Compatibility & Prerequisites](Compatibility-EN) (factory Wi‑Fi AP `uap0`, active OEM wired CarPlay, M.I.B. installed, iPhone paired over OEM Classic Bluetooth; `chefranov/mhi2-au37x-carplay` `v1.1.15 ~ v1.1.17` is optional but recommended for full Virtual Cockpit integration — note that `v1.2.x+` includes experimental built-in native wireless CarPlay and is untested for coexistence; when pairing with this project, do not upgrade to `v1.2.x+` and never enable both wireless CarPlay implementations together).
2. **Create a full M.I.B. OEM backup** and keep it safely stored off-car.
3. **Prepare a FAT32 SD card**:
   - If your SD card already has a `mod/custom.sh` from another tool, back it up first.
   - Copy **`mod/custom.sh`** and **`mod/mhi2_wcp/`** from the extracted archive into the `mod/` folder on the root of your SD card:

```text
<SD Root>/
└── mod/
    ├── custom.sh
    └── mhi2_wcp/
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

## 3. Standard Installation & Lossless Upgrade via M.I.B. Green Menu

> [!TIP]
> The release archive sets `mod/mhi2_wcp/ACTION.txt` to read-only **`CHECK`** by default so running it the first time makes zero flash changes.

### 1. Read-Only Pre-Flight Check (`CHECK`)
1. Insert the SD card into **SD1**, open the Engineering Menu, and run **`M.I.B. -> Advanced Settings -> Run Custom Script`**.
2. Wait for completion and verify the output shows:
   - `Firmware train lock : PASS (...)`
   - `Install state : stock` (fresh install) or `installed` (in-place upgrade)
   - `Package files : PASS`
   - `MHI2 WCP CHECK: PASS`
3. The check also logs `chefranov/mhi2-au37x-carplay` coexistence status (`libcarplay_hook.so` / `coverart_hook.jar`) and writes a sanitized log to `MHI2_WCP_DIAG/wcp-installer-XX.log`. Do not proceed if `CHECK` reports an `ERROR`.

### 2. On-Device Patching & Installation (`INSTALL`)
1. Edit `mod/mhi2_wcp/ACTION.txt` on the SD card and change the first line from `CHECK` to **`INSTALL`** (plain LF text).
2. Re-insert into SD1 and run **`M.I.B. -> Advanced Settings -> Run Custom Script`** again.
3. The transactional installer performs:
   - Fresh install: saves SHA-1 verified stock backups of the three OEM executables to SD **`MHI2_WCP_BACKUP/stock/`**;
   - Remounts `/mnt/app` read-write, verifies stock SHA-1 hashes, patches targets locally into a staging folder using `wcp_patch`, and re-verifies target SHA-1 hashes;
   - Installs `/mnt/app/mhi2_wcp/`, the three minimal service wrappers (preserving `.orig` stock binaries), and the standalone GEM menu entry `/mnt/app/eso/hmi/engdefs/y_mhi2_wcp.esd`;
   - **Lossless in-place upgrade (from `v0.1.0-beta.1` / `beta.2` / `k0730-052prod-test*`)**: no uninstall needed—preserves existing `.orig` stock baselines, migrates pairing data and settings from `/mnt/ota/p0916_wcp` to `/mnt/ota/mhi2_wcp`, cleans legacy `/mnt/app/p0916_wcp` & `y_p0916_wcp.esd` upon success, and records `/mnt/ota/mhi2_wcp/core_baseline.txt` for opt-in core grabbing;
   - Syncs and restores `/mnt/app` back to read-only.
4. Confirm **`MHI2 WCP INSTALL: PASS (reboot MMI to start Wireless CarPlay).`**.

### 3. Remove SD Card & Reboot MMI
1. Eject the SD card and perform an MMI reboot.
2. Make sure the head unit's onboard Wi‑Fi AP is enabled. Bonded iPhones will automatically complete Bluetooth iAP2 authentication and Wi‑Fi handover ~10–15 seconds after cold boot without the SD card inserted.
3. **Daily note**: If you plug in a wired USB CarPlay cable while wireless CarPlay is active, the wireless virtual device yields cleanly without resetting USB and automatically resumes wireless after unplug debounce.

---

## 4. Optional: SSH CLI Execution

If SSH is available, you can invoke the exact same installer directly from QNX shell while the SD card is inserted:

```sh
# 1) Read-only check
/bin/sh /fs/sda0/mod/mhi2_wcp/wcp_installer.sh check --pkg-dir /fs/sda0/mod/mhi2_wcp --sd-dir /fs/sda0

# 2) Install or in-place upgrade
/bin/sh /fs/sda0/mod/mhi2_wcp/wcp_installer.sh install --pkg-dir /fs/sda0/mod/mhi2_wcp --sd-dir /fs/sda0

# 3) Inspect install & coexistence state
/bin/sh /fs/sda0/mod/mhi2_wcp/wcp_installer.sh status --pkg-dir /fs/sda0/mod/mhi2_wcp --sd-dir /fs/sda0

# 4) Restore OEM binaries and remove owned files
/bin/sh /fs/sda0/mod/mhi2_wcp/wcp_installer.sh restore --pkg-dir /fs/sda0/mod/mhi2_wcp --sd-dir /fs/sda0
```

---

## 5. Fail-Safe Bypass, OEM Restore (`RESTORE`) & Emergency Dump

### 1. Zero-Flash Fail-Safe Bypass
- Place an empty file named **`mhi2_wcp_disable`** (uppercase or legacy `p0916_wcp_disable` also recognized) on the root of any FAT32 SD card or USB drive and reboot the MMI: all three service wrappers immediately bypass extensions and `exec` the stock `.orig` binaries;
- Whenever the unit boots outside `normal` mode (such as **SWDL** firmware flashing), all wrappers bypass automatically.

### 2. SHA-1 Byte-Exact OEM Restore & Cleanup (`RESTORE`)
To uninstall completely back to stock binaries:
1. Change the first line of `mod/mhi2_wcp/ACTION.txt` on the SD card to **`RESTORE`**;
2. Run **`M.I.B. -> Advanced Settings -> Run Custom Script`** in SD1;
3. The installer verifies `.orig` (or SD `MHI2_WCP_BACKUP/stock/` / legacy `P0916_WCP_BACKUP/stock/`) SHA-1 hashes, atomically restores `connectionmanager`, `smartphone_integrator`, and `btstack` in reverse order, removes `.orig` backups, stops the daemon, cleans `/ramdisk` files and the allocated Wi‑Fi Vendor IE slot, restores firewall rules, and removes both new and legacy GEM `.esd` files plus `/mnt/app/{mhi2_wcp,p0916_wcp}` and `/mnt/ota/{mhi2_wcp,p0916_wcp}`;
4. Confirm **`MHI2 WCP RESTORE: PASS (stock programs restored, reboot MMI).`**, remove the SD card, and reboot the MMI.

> [!NOTE]
> `RESTORE` restores all three OEM service binaries byte-for-byte and removes all owned directories and the GEM menu entry; previously remembered Wi‑Fi device entries inside MMI Connection Manager may persist, do not affect OEM behavior, and are cleanly reused without duplicates if you reinstall later.

### 3. Emergency RAM Diagnostic Dump (`DUMP`) & Opt-In Core Grab
- Create an empty file **`MHI2_WCP_DUMP.TXT`** (or legacy `P0916_WCP_DUMP.TXT`) on the SD card root (or set `ACTION.txt` to `DUMP`) and run `M.I.B. -> Run Custom Script` to generate a sanitized snapshot at **`MHI2_WCP_DIAG/wcp-ram-dump-XX.txt`** (capturing `/ramdisk` state, process list, Wi‑Fi/PF state, runtime logs including `certprep.log`, and filtered `sloginfo`).
- Regular log exports never include core dumps; for private crash triage, place **`MHI2_WCP_GRAB_CORES.TXT`** on SD root before running GEM `Export RAM Logs to SD Card` (see [GEM Control Menu](GEM-Control-Menu-EN)).

> [!NOTE]
> See [GEM Control Menu](GEM-Control-Menu-EN), [Third-Party VC Hooks](Third-Party-VC-Hooks-EN), and [Auto-Start & Stock Restore](Auto-Start-and-Clean-Restore-EN) for further details.
