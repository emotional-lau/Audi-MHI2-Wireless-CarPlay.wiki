# Audi MHI2 Native Wireless CarPlay Implementation Wiki

**English** | [简体中文](Home)

> [!WARNING]
> **Free & Open Source Notice / Disclaimer & Assumption of Risk**
>
> This project is Free & Open Source Software under **GNU GPLv3** (do not pay for this), provided "AS IS" without warranty of any kind for automotive QNX and wireless CarPlay technical research. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

This Wiki documents the complete technical implementation of **native wireless Apple CarPlay** on classic Audi **Harman MHI2 (NVIDIA Tegra, QNX 6.5 ARM32)** head units—reusing onboard Bluetooth, the factory Wi‑Fi access point (`uap0`), and stock `libairplay.so (210.81)`. Without touching system-level boot partitions or replacing OEM Wi‑Fi drivers, the design delivers cardless cold-boot auto-start, full wireless Audi Virtual Cockpit integration, and SHA-1 verified byte-exact OEM binary restoration with clean owned-file removal, while preserving OEM wired USB CarPlay and Bluetooth telephony/audio.

> [!IMPORTANT]
> **Current Status: Official Release [`v1.0.0`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v1.0.0) Now Live (CN Multi-Firmware Debut)**
>
> - **Officially supported in `v1.0.0`**: CN **`MHI2_CN_AU37x_P0916` (MU0916)** (plus byte-identical sibling **`MHI2_CN_AU37x_P1003`**) and CN **`MHI2_CN_AUG22_K0730` (MU0729 / `052PROD`)**, alongside the full GPLv3 source tree.
> - **Roadmap**: EU firmware support (`MHI2_ER_AU57x_K3663`, `MHI2_ER_AUG22_K3344 / K3346`, currently in experimental test builds) and CN `AU57x K1006_2` will be added in **future official releases once field testing completes**, along with **single-package multi-firmware support (subject to practical evaluation)**. Community Forks and PRs are welcome!
> - Release packages distribute **zero OEM binaries**, relying on local on-device patching verified against stock ELF SHA-1 hashes directly on the head unit.

---

## 1. Real-Vehicle Milestone Timeline

| Date | Verified Real-Vehicle Milestone |
| :--- | :--- |
| **2026-11-16** | Project initiation and read-only structural mapping of the target firmware |
| **2026-11-19 ~ 11-22** | Bluetooth iAP2/MFi authentication, onboard Wi‑Fi credential handover, HAP pairing/encryption, `800×480` H.264 main screen projection, and MMI rotary knob control |
| **2026-11-23 ~ 11-25** | Zero-stutter wireless audio across all streams (48 kHz AAC-LC media + 16 kHz Opus navigation/voice/Siri), zero-flash pairing persistence, graceful Classic Bluetooth release, and No-SIM popup suppression |
| **2026-11-26 ~ 11-27** | Audi Virtual Cockpit cluster map coexistence and 33.7-minute zero-crash high-concurrency drive verification |
| **2026-12-01 ~ 12-02** | Full wireless Virtual Cockpit suite: Now Playing metadata & 1 Hz smooth progress, cellular signal bars, album cover art, 3D turn-by-turn maneuver cards (RGI), call recents/popups/bidirectional call controls, and automatic global timezone + DST sync |
| **2026-12-06** | **Overall core system & cardless daily auto-start verified on real vehicle**: cardless cold-boot auto-start, standalone GEM control menu, SHA-1 byte-exact clean restore, and 45-minute zero-underrun drive test |
| **2026-12-07** | **Generalization & multi-device Bluetooth verified on real vehicle**: runtime onboard Wi‑Fi credential/AP discovery, dynamic local Bluetooth address & accessory identity, adaptive free Wi‑Fi Vendor IE slot selection, multi-iPhone scheduling & peer name capture, followed by a **3 h 23 m** continuous full-load drive test |
| **2026-12-13 ~ 12-14** | **Deep-sleep & longevity polish**: Bluetooth shutdown async lifecycle and strict-alignment hardening passed multi-cycle overnight deep-sleep cold-boot and 45-minute drive regressions with zero new shutdown core dumps; bounded `512 KiB` receiver log rotation & 60 s request rollup verified on-car (~**85%** log size reduction, `/ramdisk ~2%`) |
| **2026-12-15** | **All planned CN P0916 core features verified on real vehicle**: Real UTF-8 peer naming (`<Device Name> (WiFi)` on cold-boot insertion), clean active vs. passive disconnect separation (MMI uncheck stays disconnected, instant reconnect on re-check, unexpected drops auto-recover), and **wired-USB CarPlay priority yield** (yielding without USB reset and resuming wireless after unplug debounce) all passed real-vehicle testing (`/ramdisk ~2%`, zero new core dumps, zero steady-state underruns) |
| **2026-12-16** | **Zero-OEM-binary installer, `FAAD2` GPLv3 release & `v0.1.0-beta.1` published**: Completed `FAAD2 2.11.4` (pure-C fixed-point AAC-LC) decoder replacement, standalone MFi helpers, and on-device delta patcher verification covering in-place upgrade, wired USB switchover, SHA-1 verified OEM restoration with owned-file/GEM removal, fresh stock install with cardless cold boot, zero-underrun 48 kHz AAC playback, and `certprep.log` export (`/ramdisk ~2%`, zero new core dumps); published full GPLv3 source and five-gate-verified **`v0.1.0-beta.1`** Pre-release (`427,035 B` ZIP, zero OEM binaries; later yanked due to missing `tr` on fresh install — use `v0.1.0-beta.2`) |
| **2026-12-21** | **`v0.1.0-beta.2` real-vehicle verification & release**: Replaced missing `tr` with native `wcp_wifi_cfg --gen-uuid` and added orphan `identity.v1` cleanup for seamless upgrades from `beta.1` (Issue #11); fixed concurrent `AirPlayReceiverSessionTearDown` deadlock (`TIMEOUT_SHUTDOWN`), added `mdnsd`-down (`-65563`) dial circuit-breaker, disconnect diagnostics, and OOM 2-FD audio socket cleanup; allowlisted offline byte-identical CN sibling `MHI2_CN_AU37x_P1003` (MU0916), aligned GEM `disable.sh` notice, and verified `chefranov` compatibility up to `v1.1.17`; passed full on-car verification (in-place upgrade, `Clear Pair` fresh setup, cold-boot reconnect, USB yield, zero-underrun audio) and five-gate packaging (`428,945 B` ZIP, zero OEM binaries) |
| **2026-12-23 ~ 12-25** | **Official Release [`v1.0.0`](https://github.com/emotional-lau/Audi-MHI2-Wireless-CarPlay/releases/tag/v1.0.0) verified & published (CN multi-firmware debut)**: Fixed `btstack` `EVM_Process` priority-1 `MoveList` crash (`priority = 1 -> 2`); merged real-vehicle-verified CN `MHI2_CN_AUG22_K0730 (052PROD)` profile and `uap_bss_started`-first cold-boot AP recovery; unified user-facing branding/paths to **`MHI2 Wireless CarPlay` / `mhi2_wcp` / `=>MHI2_WCP<=`** with lossless legacy migration verified on-car; added opt-in allowlisted core grab (`MHI2_WCP_GRAB_CORES.TXT`), third-party VC `hooks.d/` open interface, and GEM open-source anti-scam notice; published two five-gate CN release archives while EU and C7.5 experimental tests continue |

---

## 2. Wiki Navigation Map

### 1. Overview & Compatibility (Open Now)

| Page | Summary |
| :--- | :--- |
| [Home](Home-EN) | Project positioning, release status notice, and real-vehicle milestone timeline |
| [Compatibility](Compatibility-EN) | Supported firmwares (`P0916`/`P1003`, `K0730 052PROD`), experimental/EU roadmap, excluded platforms, and `chefranov/mhi2-au37x-carplay` coexistence |

### 2. Technical Implementation (Open Now)

| Page | Summary |
| :--- | :--- |
| [Architecture Overview](Architecture-Overview-EN) | End-to-end data/control flow, OEM subsystem reuse boundaries, and module responsibilities |
| [Bluetooth & Wi‑Fi Handover](Bluetooth-and-WiFi-Handover-EN) | Multi-device Bluetooth discovery with encrypted ACL gating, onboard MFi signing, runtime credential/identity resolution, adaptive Vendor IE, and silent network supervision |
| [AirPlay & Audio](AirPlay-and-Audio-EN) | Stock `libairplay.so (210.81)` HAP runtime extension, chained `LD_PRELOAD` hosting, No-SIM popup suppression, and separated AAC-LC / Opus audio relay |
| [Virtual Cockpit Integration](Virtual-Cockpit-Integration-EN) | Secondary cluster map loopback relay plus unified standard-command wireless iAP2 bridging for metadata, 1 Hz progress, cover art, signal bars, RGI arrows, telephony, and dynamic timezone |
| [Auto-Start & Stock Restore](Auto-Start-and-Clean-Restore-EN) | Minimal three-service wrapper auto-start, three anti-brick safeguards, split read-only/persistent storage, standalone GEM control page, and SHA-1 byte-exact OEM binary restore with owned-file cleanup |
| [Third-Party VC Hooks (`hooks.d`)](Third-Party-VC-Hooks-EN) | Four-layer contract and `/mnt/ota/mhi2_wcp/hooks.d/*.sh` lifecycle hook convention for third-party Virtual Cockpit mods |

### 3. User Guides (Open Now)

| Page | Summary |
| :--- | :--- |
| [Installation & Stock Restore](Installation-and-Uninstall-EN) | `v1.0.0` download & SHA-256 verification, M.I.B./SSH install & lossless legacy upgrade, fail-safe bypass, `RESTORE`, and `DUMP` |
| [GEM Control Menu](GEM-Control-Menu-EN) | Cardless `=>MHI2_WCP<=` menu walkthrough, opt-in core grab, and status output reference |
| [FAQ](FAQ-EN) | Multi-firmware support, wired/VC coexistence, GPLv3 compliance, and troubleshooting |

---

## 3. Referenced Projects & Attribution

Protocol research and architectural design referenced the following 6 open-source community projects:

1. **[joeyQuery/MHI2-wirelessCarPlay](https://github.com/joeyQuery/MHI2-wirelessCarPlay)** — Classic MHI2 Bluetooth iAP2 / DIO / AirPlay boundary tracing and firmware comparison notes.
2. **[korhojoa/mib2-extenders](https://github.com/korhojoa/mib2-extenders)** — MIB2 High (QNX) Bluetooth service lifecycle management, Wi‑Fi AP integration, and platform extension architecture.
3. **[luka-dev/mib2q-carplay-rgi](https://github.com/luka-dev/mib2q-carplay-rgi)** — Wireless CarPlay protocol stages, Bonjour discovery and session trigger, system integrator architecture, stock AirPlay `210.81` interaction boundaries, standalone GEM control menu concept, and manifest-based clean uninstall design.
4. **[congobg/MHI2Q_WiFi_CarPlay](https://github.com/congobg/MHI2Q_WiFi_CarPlay)** — Stock `libairplay.so (210.81)` wireless audio relay design, format advertisement rules, Opus mic uplink, and startup-mode bypass / emergency disable anti-brick guard concepts.
5. **[chefranov/mhi2-au37x-carplay](https://github.com/chefranov/mhi2-au37x-carplay)** — Audi MHI2 AU37x Virtual Cockpit cluster projection and extension suite; our wireless architecture coexists cleanly with `v1.1.15 ~ v1.1.17` and drives all of its cluster features wirelessly.
6. **[Mr-MIBonk/M.I.B._More-Incredible-Bash](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash)** — MIB2 community maintenance and green-menu custom-script installation ecosystem.

Special thanks also go to **Antigravity (AI collaborator)** for continuous technical collaboration across protocol analysis, offline QNX/ARM32 build and emulation testing, audio/protocol architecture refinement, and documentation maintenance.

> [!NOTE]
> All references above are strictly limited to public protocol specifications and architectural research; all first-party code was written independently (clean-room), integrating only compliant open-source audio codecs `FAAD2` (`GPL-2.0-or-later`) and `libopus` (`BSD-3-Clause`), and released as Free & Open Source Software under **GNU GPLv3** (see `LICENSE` and `THIRD_PARTY_NOTICES.txt` in the main repository). The author has never authorized any paid services or commercial bundles; any redistribution must strictly comply with GNU GPLv3.
