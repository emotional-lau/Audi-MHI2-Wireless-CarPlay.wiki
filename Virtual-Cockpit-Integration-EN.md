# Virtual Cockpit Wireless Integration

**English** | [简体中文](Virtual-Cockpit-Integration)

A core goal of this project is bringing the wireless **Audi Virtual Cockpit** experience on par with wired USB CarPlay. Built to coexist with **[chefranov/mhi2-au37x-carplay](https://github.com/chefranov/mhi2-au37x-carplay) (`v1.1.15 ~ v1.1.17` recommended; `v1.2.x+` includes experimental built-in native wireless CarPlay and is untested for coexistence — stay on `v1.1.15 ~ v1.1.17` when pairing with this project)**, the architecture pairs a **secondary screen loopback relay** with a **unified wireless iAP2 bridge over standard AirPlay commands** to drive all seven cluster features.

---

## 1. Chained Coexistence with Cluster Extensions

1. **Prepended `LD_PRELOAD` Chaining**
   - `dio_manager` launches with our runtime hook library prepended ahead of `libcarplay_hook.so`: our layer handles HAP cryptography, wireless audio, secondary-screen relay, and iAP2 extraction, then transparently passes standard screen and status callbacks down the chain.
2. **Read-Only Background Supervision**
   - The background daemon supervises `altscreen_render` and `maneuver_render` availability without remounting `/mnt/app` read-write during normal driving.

---

## 2. Full Cluster Feature Implementation

```mermaid
flowchart LR
    iPhone["iPhone (iOS CarPlay)"]
    Hook["AirPlay Runtime Extension (dio_manager)"]
    AltRelay["Cluster Map Loopback Relay"]
    IAPBridge["Wireless iAP2 Parser & Command Bridge"]
    PPS["QNX PPS (/ramdisk/pps/iap2/*)"]
    Bus["Local CarplayBus Stream (127.0.0.1:19810)"]
    Cluster["Virtual Cockpit Renderers (altscreen / maneuver / rgd_hook)"]

    iPhone -->|"Secondary H.264 Stream (ChaCha20)"| Hook
    Hook -->|"Decrypt & Loopback Translate"| AltRelay --> Cluster
    iPhone <-->|"HTTP POST /command (iAPSendMessage)"| Hook
    Hook <--> IAPBridge
    IAPBridge -->|"Now Playing / 1 Hz Progress / Call State"| PPS --> Cluster
    IAPBridge <-->|"Cover Art PNG / Signal / RGI / Recents / Call Control / Timezone"| Bus <--> Cluster
```

| Cluster Feature | Implementation Mechanism |
| :--- | :--- |
| **1. Full-Screen Cluster Map (`type=111`)** | Decrypts the wireless `ChaCha20-Poly1305` secondary display stream, derives compatible local stream keys, and relays the frames over loopback directly into `altscreen_render` |
| **2. Now Playing Metadata & 1 Hz Smooth Progress** | Reuses standard AirPlay `HTTP POST /command` (`iAPSendMessage`) rather than a heavy side channel. Writes Title/Artist/Album/duration deltas to `/ramdisk/pps/iap2/nowplaying`, applies `+500 ms` rounding alignment, and uses `CLOCK_MONOTONIC` 1 Hz boundary prediction so progress bars advance smoothly without beat-jitter |
| **3. Live Album Cover Art** | Enables dual-session iAP2 `FileTransfer`, reassembles incoming artwork chunks, scales and encodes them in memory to `170×170` PNGs in a rotating cache, and notifies `coverart_hook` over `CarplayBus` (paired with `chefranov v1.1.15 ~ v1.1.17` for lock-free callback rebinding across track skips and Siri interruptions) |
| **4. Cluster Cellular Signal Bars** | Subscribes to iAP2 telephony communication updates and pushes live signal strength and registration changes via `CarplayBus`, cleanly resetting to OEM state on wireless disconnect |
| **5. 3D Turn-by-Turn Maneuver Cards (RGI)** | Advertises iAP2 route-guidance capability, parses maneuver lists and turn events, and drives `rgd_hook` / `maneuver_render` over `CarplayBus`, resetting cleanly when navigation ends |
| **6. Phone Recents, Popups & Bidirectional Call Controls** | Pre-creates both `nowplaying` and `telephony` PPS files prior to reader startup to avoid subscription races; handles recent-call lists, cluster dial-out, live call popups, and a persistent non-blocking `CarplayBus` command socket that translates cluster answer/hangup/mute/hold/swap actions directly into iAP2 telephony commands |
| **7. Global Dynamic Timezone & DST Sync** | Processes standard iAP2 `DeviceTimeUpdate` messages alongside optional overrides and POSIX `TZ`, automatically updating `CarplayBus` timezone/DST offsets and re-pushing recent call timestamps within milliseconds whenever timezone or daylight-saving state changes |
