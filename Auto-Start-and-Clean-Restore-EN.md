# Cardless Auto-Start, Anti-Brick Safeguards & OEM Stock Restore

**English** | [简体中文](Auto-Start-and-Clean-Restore)

> [!WARNING]
> **Free & Open Source Notice / Disclaimer & Assumption of Risk**
>
> This project is Free & Open Source Software under **GNU GPLv3** (do not pay for this), provided "AS IS" without warranty of any kind for automotive QNX and wireless CarPlay technical research. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

To provide **cardless cold-boot auto-start** alongside **minimal flash exposure** and **SHA-1 verified byte-exact OEM binary restoration**, the runtime and installer follow four strict principles: minimal touchpoints, isolated storage, three-layer fail-safe guards, and SHA-1 verified reverse-order cleanup.

---

## 1. Minimal Touchpoints via Three Thin Application Wrappers

The architecture **never modifies** system-wide boot managers (`servicemgrmibhigh`, `lsd.sh`), `/mnt/system`, `/etc/pf.conf`, or OEM Wi‑Fi drivers. Instead, only three application entry points are replaced with tiny POSIX shell wrappers (preserving `.orig` stock copies alongside them):

1. **`btstack` wrapper**: Initializes runtime symlinks and starts the enhanced Bluetooth stack directly at boot;
2. **`smartphone_integrator` wrapper**: Prepares runtime links and launches System Integrator with chained `LD_PRELOAD` propagation;
3. **`connectionmanager` wrapper**: Launches Connection Manager with No-SIM popup suppression.

Because interception happens cleanly before OEM services start, **no runtime process killing or hot-reloading is required**, eliminating runtime chip resets and state desynchronization.

---

## 2. Three Anti-Brick Safeguards (Fail-Safe)

Every wrapper validates three independent safety gates before launching any custom payload—falling back immediately to stock `.orig` if any condition triggers so display output, backup camera, M.I.B., and OEM flashing remain protected:

1. **Boot-Mode Bypass**: Checks `/dev/ooc/startup`; whenever the unit is not in `normal` boot mode (such as SWDL firmware flashing), all extensions are bypassed and stock `.orig` executes immediately;
2. **Software & Removable-Media Kill Switch**: Immediately bypasses extensions if a persistent disable flag exists or if an emergency disable file is detected on any inserted SD card or USB drive;
3. **Integrity Self-Fallback**: Automatically executes stock `.orig` if any payload directory or executable is missing or unreadable.

---

## 3. Split Isolated Storage & RAM-Only Logging

| Storage Area | Contents | Rationale |
| :--- | :--- | :--- |
| **Read-Only Payload Directory (isolated under `/mnt/app`)** | Core runtime payloads, hook library, Wi‑Fi config helper, daemon scripts, and defaults | `/mnt/app` mounts early enough for service startup with ample space and full cardless independence |
| **Persistent State Directory (isolated under `/mnt/ota`)** | Last-connected peer record and wireless pairing state | Survives in-place payload upgrades cleanly without losing paired device priority |
| **RAM-Only Live Logging (`/ramdisk`)** | Runtime diagnostic logs and lightweight status flags | **Zero flash wear, zero FAT32 I/O stalls, and zero power-loss corruption risk**; bounded `512 KiB` single-backup rotation plus 60 s high-frequency request rollup (~85% smaller on-car) keep steady-state `/ramdisk` usage around **`~2%`**, with optional low-frequency snapshot archiving when a dedicated log SD card is inserted |

---

## 4. Standalone GEM Green Engineering Menu Page

A single standalone `.esd` definition under `/mnt/app/eso/hmi/engdefs/` (without altering OEM `.esd` files or polluting M.I.B.'s own folders, and **accessible even with the SD card removed**) provides four maintenance actions:

- **Live Status Overview**: Displays enable/disable state, core process health, connection flags, and `/ramdisk` capacity/usage;
- **Enable / Disable Wireless Mode**: Dedicated idempotent buttons toggling wireless CarPlay vs. OEM wired mode (reverting all three service wrappers to stock `.orig` binaries for pure OEM wired mode);
- **One-Click Sanitized Log Export**: Copies runtime diagnostics from `/ramdisk` to SD card;
- **Clear Wireless Pairing**: Separated at the bottom of the menu; automatically saves a timestamped backup to SD card if inserted, and intentionally omits one-tap uninstall or reboot buttons to prevent accidental triggers.

---

## 5. Transactional Install & SHA-1 Byte-Exact OEM Stock Restore

1. **Transactional Install & In-Place Upgrade**
   - Shares one core engine across M.I.B. `Run Custom Script` and SSH CLI;
   - Verifies firmware train (`CachedTrain.txt`) and full SHA-1 manifests before touching flash, snapshots stock originals to SD card prior to installation, stages atomically on the same partition, rolls back automatically via `trap` on error, and restores original partition `ro/rw` mount flags. In-place upgrades preserve the original stock `.orig` baseline.
2. **Reverse-Order Byte-Exact OEM Restore & Owned-File Cleanup (`RESTORE`)**
   - Verifies `.orig` (or SD snapshot) SHA-1 matches the stock baseline, atomically restores all three service executables and re-verifies SHA-1 before removing `.orig` files;
   - Stops the background daemon, clears `/ramdisk` IPC nodes, restores OEM firewall state, and removes only the allocated Wi‑Fi Vendor IE slot;
   - Deletes the standalone GEM `.esd` and both isolated project directories (writing uninstall logs only to SD card), leaving all three OEM binaries restored byte-for-byte and all project-owned files removed after reboot (remembered Wi‑Fi device entries in MMI Connection Manager may persist and are cleanly reused without duplicates on reinstall).

> [!NOTE]
> **Zero-OEM-Binary On-Device Patching (Verified on Real Vehicle & Published in `v0.1.0-beta.2`)**: Release packages contain **no modified Audi/Harman OEM ELF binaries**—only original libraries, standalone MFi helper tools, compact delta payloads, and an on-device patcher that verifies stock ELF SHA-1 hashes directly on the head unit before synthesizing targets locally. The latest public Pre-release **`v0.1.0-beta.2`** (targeting CN `P0916` and allowlisting offline byte-identical sibling `P1003`) is now live; see [Installation & Stock Restore](Installation-and-Uninstall-EN) for full instructions.
