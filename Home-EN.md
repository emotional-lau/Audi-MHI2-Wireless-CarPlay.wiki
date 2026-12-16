# Audi MHI2 CN P0916 Native Wireless CarPlay Implementation Wiki

**English** | [简体中文](Home)

> [!WARNING]
> **Disclaimer & Assumption of Risk**
>
> This project and its documentation are provided strictly for personal, non-commercial technical study and research, "AS IS" without warranty of any kind. Any modification, flashing, installation, or uninstallation on a vehicle head unit carries inherent risk (including system instability, feature malfunction, data loss, or head-unit damage). **The author (`@emotional-lau`) assumes zero liability for any direct or indirect risk, damage, or loss resulting from referencing, installing, flashing, or uninstalling any part of this project. By proceeding with any flashing or installation, you acknowledge and agree that you do so entirely at your own risk; always create a full OEM backup via M.I.B. beforehand.**

---

This Wiki documents the complete technical implementation of **native wireless Apple CarPlay** on the classic Audi **MHI2 (`MHI2_CN_AU37x_P0916` / MU0916, NVIDIA Tegra, QNX 6.5 ARM32)** head unit—reusing onboard Bluetooth, the factory Wi‑Fi access point (`uap0`), and stock `libairplay.so (210.81)`. Without touching system-level boot partitions or replacing OEM Wi‑Fi drivers, the design delivers cardless cold-boot auto-start, full wireless Audi Virtual Cockpit integration, and SHA-1 verified byte-exact OEM binary restoration with clean owned-file removal, while preserving OEM wired USB CarPlay and Bluetooth telephony/audio.

> [!IMPORTANT]
> **Release Status & Real-Vehicle Verification Timeline**
>
> - End-to-end real-vehicle testing—including cardless cold-boot auto-start, the full Virtual Cockpit extension suite, and multi-device generalization—was completed on **December 6–7, 2026** (followed by a **3 h 23 m** continuous full-load drive test), and the **zero-OEM-binary on-device patching installer** with standalone MFi helpers completed closed-loop on-car verification on **December 16, 2026**.
> - **The next update will publish the first public `Pre-release` for CN `MHI2_CN_AU37x_P0916`** (only final third-party audio codec license compliance and release packaging checks remain).
> - **This upcoming pre-release only targets CN `MHI2_CN_AU37x_P0916`; adaptation for other firmwares is TBD (no ETA).**
> - Release packages distribute **zero OEM binaries**, relying on local on-device patching verified against stock ELF SHA-1 hashes directly on the head unit (already verified end-to-end on real vehicle).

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
| **2026-12-16** | **Zero-OEM-binary on-device patching installer verified end-to-end on real vehicle**: Standalone original MFi helpers and the on-device delta patcher passed in-place upgrade, wired USB switchover, SHA-1 verified byte-exact restoration of all three OEM binaries with owned-file and GEM removal, fresh install from stock with cardless cold-boot auto-start, and candidate pre-check & upgrade (~797 KB package, zero OEM binaries, `/ramdisk ~2%`, zero new core dumps); the **next update** will publish the first CN `P0916` `Pre-release` after final third-party audio codec license compliance and packaging checks |

---

## 2. Wiki Navigation Map

### 1. Overview & Compatibility (Open Now)

| Page | Summary |
| :--- | :--- |
| [Home](Home-EN) | Project positioning, release status notice, and real-vehicle milestone timeline |
| [Compatibility](Compatibility-EN) | `MHI2_CN_AU37x_P0916` prerequisites, excluded platforms, and `chefranov/mhi2-au37x-carplay` coexistence |

### 2. Technical Implementation (Open Now)

| Page | Summary |
| :--- | :--- |
| [Architecture Overview](Architecture-Overview-EN) | End-to-end data/control flow, OEM subsystem reuse boundaries, and module responsibilities |
| [Bluetooth & Wi‑Fi Handover](Bluetooth-and-WiFi-Handover-EN) | Multi-device Bluetooth discovery with encrypted ACL gating, onboard MFi signing, runtime credential/identity resolution, adaptive Vendor IE, and silent network supervision |
| [AirPlay & Audio](AirPlay-and-Audio-EN) | Stock `libairplay.so (210.81)` HAP runtime extension, chained `LD_PRELOAD` hosting, No-SIM popup suppression, and separated AAC-LC / Opus audio relay |
| [Virtual Cockpit Integration](Virtual-Cockpit-Integration-EN) | Secondary cluster map loopback relay plus unified standard-command wireless iAP2 bridging for metadata, 1 Hz progress, cover art, signal bars, RGI arrows, telephony, and dynamic timezone |
| [Auto-Start & Stock Restore](Auto-Start-and-Clean-Restore-EN) | Minimal three-service wrapper auto-start, three anti-brick safeguards, split read-only/persistent storage, standalone GEM control page, and SHA-1 byte-exact OEM binary restore with owned-file cleanup |

### 3. User Guides (Opening in the Next Update with the Pre-release)

| Page | Status |
| :--- | :--- |
| [Installation & Stock Restore](Installation-and-Uninstall-EN) | ⏳ Coming Next Update — full download verification and install/restore steps will be published alongside the `P0916 Pre-release` |
| [GEM Control Menu](GEM-Control-Menu-EN) | ⏳ Ready & Previewed — overview of the four verified Green Engineering Menu controls |
| [FAQ](FAQ-EN) | ⏳ Ready & Previewed — answers covering firmware scope, coexistence, safety, and licensing |

---

## 3. Referenced Projects & Attribution

Protocol research and architectural design referenced the following 6 open-source community projects:

1. **[joeyQuery/MHI2-wirelessCarPlay](https://github.com/joeyQuery/MHI2-wirelessCarPlay)** — Classic MHI2 Bluetooth iAP2 / DIO / AirPlay boundary tracing and firmware comparison notes.
2. **[korhojoa/mib2-extenders](https://github.com/korhojoa/mib2-extenders)** — MIB2 High (QNX) Bluetooth service lifecycle management, Wi‑Fi AP integration, and platform extension architecture.
3. **[luka-dev/mib2q-carplay-rgi](https://github.com/luka-dev/mib2q-carplay-rgi)** — Wireless CarPlay protocol stages, Bonjour discovery and session trigger, system integrator architecture, stock AirPlay `210.81` interaction boundaries, standalone GEM control menu concept, and manifest-based clean uninstall design.
4. **[congobg/MHI2Q_WiFi_CarPlay](https://github.com/congobg/MHI2Q_WiFi_CarPlay)** — Stock `libairplay.so (210.81)` wireless audio relay design, format advertisement rules, Opus mic uplink, and startup-mode bypass / emergency disable anti-brick guard concepts.
5. **[chefranov/mhi2-au37x-carplay](https://github.com/chefranov/mhi2-au37x-carplay)** — Audi MHI2 AU37x Virtual Cockpit cluster projection and extension suite; our wireless architecture coexists cleanly with `v1.1.15+` and drives all of its cluster features wirelessly.
6. **[Mr-MIBonk/M.I.B._More-Incredible-Bash](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash)** — MIB2 community maintenance and green-menu custom-script installation ecosystem.

Special thanks also go to **Antigravity (AI collaborator)** for continuous technical collaboration across protocol analysis, offline QNX/ARM32 build and emulation testing, audio/protocol architecture refinement, and documentation maintenance.

> [!NOTE]
> All references above are strictly limited to public protocol specifications and architectural research; all original code in this project is independently implemented from scratch (clean-room) with no third-party GPLv3 source code copied or linked. Copyright belongs exclusively to **@emotional-lau** (`GitHub: @emotional-lau` / `Weibo & Autohome: @emotional_lau`). Unauthorized commercial use or reselling is strictly prohibited.
