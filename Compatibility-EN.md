# Compatibility & Prerequisites

**English** | [简体中文](Compatibility)

> [!WARNING]
> **Free & Open Source Notice / Disclaimer & Assumption of Risk**
>
> This project is Free & Open Source Software under **GNU GPLv3** (do not pay for this), provided "AS IS" without warranty of any kind for automotive QNX and wireless CarPlay technical research. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

> [!IMPORTANT]
> **Current Release Target Notice**
>
> - **The latest public Pre-release [`v0.1.0-beta.2`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v0.1.0-beta.2) is now live (2026-12-21)**: primary real-vehicle-verified target CN `MHI2_CN_AU37x_P0916` (MU0916), plus offline byte-identical sibling `MHI2_CN_AU37x_P1003` (MU0916) allowlisted in the installer.
> - **Maintenance scope**: Only CN `MHI2_CN_AU37x_P0916` (and offline byte-identical sibling `MHI2_CN_AU37x_P1003`) is maintained. Adaptation for any other firmware has no ETA; community Forks and PRs are welcome.

---

## 1. Supported & Excluded Platforms

| Category | Platform & Firmware Train | Status |
| :--- | :--- | :--- |
| **Current Target** | Classic Audi Harman MHI2 (NVIDIA Tegra, QNX 6.5 ARM32): **`MHI2_CN_AU37x_P0916`** (MU0916) | ✅ **Fully verified & published in [`v0.1.0-beta.2`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v0.1.0-beta.2)** |
| **CN Sibling Allowlisted** | Classic Audi Harman MHI2 (NVIDIA Tegra, QNX 6.5 ARM32): **`MHI2_CN_AU37x_P1003`** (MU0916) | 🧪 **Allowlisted in [`v0.1.0-beta.2`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v0.1.0-beta.2) (awaiting community on-car feedback)**: Offline byte-for-byte verification confirmed all 5 core OEM ELFs and factory dependencies match `P0916` 100%, and strict 3-ELF SHA-1 locks remain enforced; not yet real-vehicle tested by the author (create a full M.I.B. backup first; feedback welcome) |
| **EU Reference Assessment** | Classic Audi Harman MHI2 (NVIDIA Tegra, QNX 6.5 ARM32): **`MHI2_ER_AU37x_P5089`** (MU1326) | 📋 **Offline read-only feasibility assessment completed**, confirming strong architectural parity with CN P0916 (Tegra MHI2, `uap0`, and AirPlay `210.81` with highly reusable core logic); however, actual porting and on-car testing have not started yet, and support remains TBD (no ETA) |
| **EU Earlier-Branch Assessment** | Classic Audi Harman MHI2 (NVIDIA Tegra, QNX 6.5 ARM32): **`MHI2_ER_AUG22_K3346` / `K3344`** (MU1438) | 📋 **Offline read-only feasibility assessment completed**, confirming the shared Tegra MHI2 / `uap0` / AirPlay `210.81` base and core binary parity across `K3344` and `K3346`, while noting an earlier branch requiring moderate System Integrator adaptation; porting has not started (no ETA) |
| **Other Classic Tegra MHI2** | Other regions or models on Tegra MHI2 (e.g., `MHI2_ER_*`, `MHI2_US_*`, `MHI2_CN_AUG22_*`, `MHI2_CN_AU57x_*`) | ⏳ **Adaptation TBD (no ETA)** |
| **Non-Tegra / Other Platforms** | Qualcomm `MHI2Q_*`, early `MHIG_*`, Technisat/Preh `MST2_*`, next-gen `MH2P_*` | ❌ **Not supported (different architecture)** |

> [!NOTE]
> If your car runs another classic Harman Tegra `MHI2_*` firmware and you would like to participate in the community firmware check, feel free to share your vehicle model and full firmware `Train` string in [GitHub Discussions](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/discussions) (no file uploads needed).

---

## 2. Vehicle Prerequisites

To run this wireless CarPlay implementation, the head unit must meet all four baseline requirements:

1. **Factory Onboard Wi‑Fi Access Point Hardware (`uap0`)**
   - The head unit must have factory onboard Wi‑Fi AP hardware enabled and working. Units without factory Wi‑Fi hardware cannot establish wireless CarPlay.
2. **Activated, Working OEM Wired Apple CarPlay**
   - Valid CarPlay activation/FEC and working OEM wired CarPlay with stock `libairplay.so (210.81)`, Bluetooth, and System Integrator components.
3. **M.I.B. (More Incredible Bash) Installed**
   - Required for the Green Engineering Menu custom-script entry point and creating a full stock backup before installation.
4. **Paired Classic Bluetooth**
   - Each iPhone must first be paired with the head unit via standard Bluetooth; initial wireless discovery and Wi‑Fi handover run over an authenticated, encrypted Classic Bluetooth link.

---

## 3. Coexistence Matrix

| OEM Feature / Third-Party Mod | Compatibility | How It Works |
| :--- | :--- | :--- |
| **OEM Wired USB CarPlay** | ✅ **100% Preserved** | Wireless sessions register as a separate virtual device; disabling wireless mode leaves OEM wired CarPlay untouched, and plugging in a CarPlay USB cable automatically yields wireless without resetting USB then resumes wireless after unplug debounce (verified on real vehicle) |
| **OEM Bluetooth (A2DP / HFP)** | ✅ **100% Preserved** | Classic Bluetooth is gracefully released after wireless Wi‑Fi handover and remains fully functional when wireless CarPlay disconnects |
| **iPhone Cellular Data (4G/5G)** | ✅ **Preserved** | Suppresses the head-unit No-SIM popup when connected to the vehicle AP without interfering with cellular data routing |
| **[chefranov/mhi2-au37x-carplay](https://github.com/chefranov/mhi2-au37x-carplay) (`v1.1.15 ~ v1.1.17`)** | ✅ **Fully Compatible (Full VC Suite)** | Coexists via chained `LD_PRELOAD` and local `CarplayBus` bridging; **`v1.1.15 ~ v1.1.17` is recommended** for out-of-the-box cluster cover art, map projection, RGI arrows, Now Playing, signal bars, and bidirectional call controls |
| **Stock Head Unit Without Cluster Mod** | ✅ **Supported (Main Screen & Audio)** | Automatically adapts when cluster extensions are absent: center-display CarPlay, all wireless audio channels, and No-SIM suppression run normally |

> [!NOTE]
> **Coexistence note for `chefranov v1.2.x` and newer**: Starting with `v1.2.x`, `chefranov/mhi2-au37x-carplay` includes its own experimental built-in native wireless CarPlay, which overlaps with this project and has not been verified for coexistence. When pairing with this project, please stay on **`v1.1.15 ~ v1.1.17`** and do not run both wireless CarPlay implementations together (choose one).
