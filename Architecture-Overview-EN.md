# Architecture Overview & Module Responsibilities

**English** | [简体中文](Architecture-Overview)

The core architectural principle of this project is **reusing the stock Audi MHI2 infotainment stack instead of rewriting CarPlay from scratch**. By interposing cleanly at narrow service boundaries on QNX 6.5 ARM32, the design reuses onboard Bluetooth, the factory Wi‑Fi AP (`uap0`), the onboard MFi coprocessor, the OEM System Integrator framework, and stock `libairplay.so (210.81)` video/audio pipelines to deliver native wireless CarPlay.

---

## 1. End-to-End System Flow

```mermaid
flowchart LR
    iPhone["iPhone (iOS CarPlay)"]
    BT["Bluetooth Extension (btstack)"]
    Signer["MFi Signing Helper (Separate Process)"]
    Daemon["Network & Wi-Fi Daemon (Vendor IE + PF)"]
    SI["System Integrator (smartphone_integrator)"]
    CM["Connection Manager (connectionmanager)"]
    DIO["AirPlay 210.81 Runtime Extension (dio_manager + LD_PRELOAD)"]
    StockMMI["Stock Center Display / nvaudio / MMI Knob"]
    VC["Virtual Cockpit Cluster Suite (chefranov)"]

    iPhone <-->|"Bluetooth RFCOMM / iAP2 Auth & Wi-Fi Handover"| BT
    BT <-->|"Local IPC Signing Requests"| Signer
    Daemon -->|"Runtime Config, Free IE Slot & Streamlined PF"| iPhone
    BT -->|"Trigger Wireless Session"| SI
    SI -->|"Process Lifecycle & Chained LD_PRELOAD"| DIO
    CM -.->|"Suppress No-SIM Popup"| StockMMI
    iPhone <-->|"Wi-Fi HAP Control + ChaCha20 Event Channel"| DIO
    iPhone -->|"H.264 Video / AAC-LC & Opus Audio"| DIO
    DIO -->|"Center Video / Decoded PCM / Bidirectional Voice"| StockMMI
    DIO -->|"Cluster Map Loopback / Unified iAP2 Bridge (PPS + CarplayBus)"| VC
```

---

## 2. Core Design Principles

| Principle | Implementation Approach |
| :--- | :--- |
| **Maximum OEM Subsystem Reuse** | H.264 rendering, MMI rotary/touch input, `nvaudio` mixing, and vehicle lifecycle states stay on stock OEM pipelines; our extensions supply only the missing wireless auth, HAP encryption, and wireless stream bridging |
| **Minimal System Footprint** | System boot managers, `/mnt/system`, `/etc/pf.conf`, and OEM Wi‑Fi drivers remain completely untouched; modifications are isolated to three narrow application wrappers and dedicated directories |
| **Zero Per-Car Hardcoding** | Vehicle AP credentials, AP activation state, local Bluetooth MAC, accessory identity metadata, and Wi‑Fi Vendor IE slots are all resolved dynamically at runtime |
| **Zero Degradation of OEM Features** | OEM wired USB CarPlay, OEM Bluetooth HFP/A2DP, and phone 4G/5G cellular data remain 100% intact; disabling wireless mode restores stock behavior immediately |
| **Clean-Room & Zero-OEM Distribution** | All extension code is independently written in C and POSIX Shell (with compliant open-source codecs `FAAD2` + `libopus`); the real-vehicle-verified `v0.1.0-beta.1` release verifies stock ELF SHA-1 hashes and patches locally on the head unit with zero OEM binaries distributed |

---

## 3. Six Core Subsystems

1. **Bluetooth Multi-Device Discovery & iAP2 Handover ([Details](Bluetooth-and-WiFi-Handover-EN))**
   - Extends the stock Bluetooth stack with multi-device scanning and encrypted ACL gating, negotiates iAP2 authentication via a dedicated onboard MFi signing helper, delivers Wi‑Fi AP credentials, and gracefully releases Classic Bluetooth once wireless CarPlay connects.
2. **Dynamic Configuration, Wi‑Fi IE & Silent Network Supervision ([Details](Bluetooth-and-WiFi-Handover-EN))**
   - Reads the vehicle AP database read-only and cross-verifies the passphrase against the active AP configuration using PBKDF2-HMAC-SHA1, injects the CarPlay Vendor IE into an automatically selected free slot, applies streamlined PF rules once `uap0` is ready, and remains silent with zero periodic polling during active sessions.
3. **System Integration Hosting & No-SIM Suppression ([Details](AirPlay-and-Audio-EN))**
   - Configures `smartphone_integrator` to manage `dio_manager` as a virtual wireless device while prepending our hook library ahead of `chefranov`'s cluster library in `LD_PRELOAD`, handles cold-boot discovery/reconnect races, and suppresses false No-SIM popups inside `connectionmanager`.
4. **AirPlay `210.81` Runtime Extension & Full Wireless Audio ([Details](AirPlay-and-Audio-EN))**
   - Implements wireless HAP pairing (`Pair-Setup` / `Pair-Verify`) and `ChaCha20-Poly1305` control/event encryption on top of stock `libairplay.so (210.81)`, separates voice/navigation (`Opus 16 kHz`) from main media (`AAC-LC 48 kHz`) advertisements, and feeds decoded PCM into the stock audio pipeline using prefill buffering and real-time scheduling priority.
5. **Virtual Cockpit Wireless Integration ([Details](Virtual-Cockpit-Integration-EN))**
   - Decrypts and loops back the secondary cluster map stream to the cluster renderer, and bridges Now Playing metadata, 1 Hz smooth progress, album cover art, signal bars, 3D RGI maneuver cards, bidirectional telephony controls, and dynamic timezone/DST updates via standard AirPlay HTTP `iAPSendMessage` commands into QNX PPS and local `CarplayBus`.
6. **Cardless Cold-Boot Auto-Start & OEM Stock Restore ([Details](Auto-Start-and-Clean-Restore-EN))**
   - Combines three anti-brick safeguards, split read-only/persistent storage, RAM-only live logging, a standalone GEM control menu, and SHA-1 byte-exact restoration of the three OEM binaries with full cleanup of project-owned files and the GEM menu entry.
