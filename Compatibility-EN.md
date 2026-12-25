# Compatibility & Prerequisites

**English** | [简体中文](Compatibility)

> [!WARNING]
> **Free & Open Source Notice / Disclaimer & Assumption of Risk**
>
> This project is Free & Open Source Software under **GNU GPLv3** (do not pay for this), provided "AS IS" without warranty of any kind for automotive QNX and wireless CarPlay technical research. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

> [!IMPORTANT]
> **Current Release Target Notice (Official [`v1.0.0`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v1.0.0))**
>
> - **Official Release `v1.0.0` is now live (2026-12-25, CN Multi-Firmware Debut)**: Officially supports CN **`MHI2_CN_AU37x_P0916` (MU0916)** (plus byte-identical sibling **`MHI2_CN_AU37x_P1003`**) and CN **`MHI2_CN_AUG22_K0730` (MU0729 / `052PROD`)**.
> - **Roadmap**: EU firmware support (`MHI2_ER_AU57x_K3663`, `MHI2_ER_AUG22_K3344 / K3346`) and CN `AU57x K1006_2` will be added in **future official releases once field testing completes**, along with **single-package multi-firmware support (subject to practical evaluation)**. Community Forks and PRs are welcome.

---

## 1. Supported & Excluded Platforms

| Category | Platform & Firmware Train | Status |
| :--- | :--- | :--- |
| **CN AU37x (8V A3/S3/RS3)** | Classic Audi Harman MHI2 (NVIDIA Tegra, QNX 6.5 ARM32): **`MHI2_CN_AU37x_P0916`** (MU0916) & sibling **`MHI2_CN_AU37x_P1003`** (MU0916) | ✅ **Officially Supported ([`v1.0.0`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v1.0.0))**: `MHI2-Wireless-CarPlay-v1.0.0-P0916-P1003.zip` (`P1003` offline byte-verified 100% identical across all 5 core OEM ELFs; strict 3-ELF SHA-1 locks enforced) |
| **CN AUG22 (B9 A4L/A5/Q5, 4M Q7)** | Classic Audi Harman MHI2 (NVIDIA Tegra, QNX 6.5 ARM32): **`MHI2_CN_AUG22_K0730`** (MU0729 / `052PROD`) | ✅ **Officially Supported ([`v1.0.0`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v1.0.0))**: `MHI2-Wireless-CarPlay-v1.0.0-K0730-052PROD.zip` (real-vehicle verified `1024×480` center screen & audio; excludes `053PROD`) |
| **CN AU57x (C7.5 A6L/A7)** | Classic Audi Harman MHI2 (NVIDIA Tegra, QNX 6.5 ARM32): **`MHI2_CN_AU57x_K1006_2`** (MU1005) | 🧪 **Experimental Testing**: Separate test Pre-release published; pending real-vehicle feedback |
| **EU Firmwares (AU57x / AUG22)** | **`MHI2_ER_AU57x_K3663`** (MU1425), **`MHI2_ER_AUG22_K3344 / K3346`** (MU1438) | 🧪 **Experimental Testing**: Separate test Pre-releases published; planned for next official release after testing completes |
| **EU Reference Assessment** | **`MHI2_ER_AU37x_P5089`** (MU1326) | 📋 Offline read-only feasibility assessment completed; porting not started |
| **Other Classic Tegra MHI2** | Other regions or models on Tegra MHI2 (e.g., other `MHI2_ER_*`, `MHI2_US_*`) | ⏳ **Adaptation TBD (no ETA; community Forks/PRs welcome)** |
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
