# AirPlay Runtime Extension & Full Wireless Audio

**English** | [简体中文](AirPlay-and-Audio)

Once Bluetooth handover brings the iPhone onto the vehicle Wi‑Fi AP, all session setup, encrypted control, display projection, and bidirectional audio run over IP. At this layer, **`smartphone_integrator` hosts the stock `dio_manager` process while a chained `LD_PRELOAD` runtime library extends stock `libairplay.so (210.81)` with wireless capabilities**.

---

## 1. System Integrator Hosting & No-SIM Popup Suppression

1. **Virtual Wireless Device Hosting (`smartphone_integrator`)**
   - Wireless sessions register under a dedicated virtual device ID cleanly isolated from OEM wired USB CarPlay (`mm-ipod`);
   - Displays sanitized UTF-8 peer names as `<Device Name> (WiFi)` directly on cold-boot insertion (falling back to `Wireless CarPlay`, refreshing cleanly on idle phone switch) so wireless and wired entries stay distinguishable in MMI;
   - Cleanly separates active vs. passive disconnects (unchecking in MMI stays disconnected with instant reconnect on re-check, while unexpected wireless drops retain automatic recovery);
   - Automatically yields via non-OTG virtual device removal (without resetting USB) and pauses wireless discovery/dialing whenever a wired CarPlay USB device attaches, then resumes wireless after unplug debounce (verified on real vehicle);
   - The stock single-shot attach sequence is split into **virtual attach → HMI discovery window (with one lightweight cold-boot re-attach retry) → fallback connect**, ensuring reliable source icon activation on cold boot and clean state synchronization on manual reconnects;
   - `dio_manager` is launched with our hook library prepended ahead of `libcarplay_hook.so` in `LD_PRELOAD`, preserving full chained compatibility with cluster projection extensions.
2. **No-SIM Popup Suppression (`connectionmanager`)**
   - Because the vehicle AP has no cellular backhaul, stock `connectionmanager` normally triggers a "No data connection / Please insert SIM card" popup whenever an iPhone connects. By suppressing wireless AP client-list popup triggers inside `connectionmanager`, the popup is eliminated without touching AP routing or affecting iPhone 4G/5G cellular data.

---

## 2. Stock `libairplay.so (210.81)` Wireless Runtime Extension

Stock `libairplay.so (210.81)` was built for wired USB CarPlay and lacks wireless discovery, HAP cryptographic pairing, and wireless audio bridging. Our `LD_PRELOAD` runtime library adds:

1. **Bonjour Discovery, Serialized Teardown & Local Control Triggering**
   - Detects the iPhone's wireless CarPlay AirPlay service upon Wi‑Fi association and initiates/maintains the local control session, while serializing full `AirPlayReceiverSessionTearDown` calls to prevent concurrent teardown races and pausing dial requests whenever service readiness drops or `mdnsd` stops (`-65563`);
2. **Wireless HAP Pairing & Encrypted Transport**
   - **Cryptographic Primitives**: Standalone C implementation of **SRP-6a, X25519, Ed25519, and HKDF-SHA-512** for initial `Pair-Setup` and subsequent cold-boot `Pair-Verify`;
   - **Zero-Flash Pairing Persistence**: Persists pairing keys and peer identities in an isolated storage store so subsequent cold boots verify and connect automatically without re-pairing;
   - **Control & Event Channel Encryption**: Transparently handles `ChaCha20-Poly1305` encryption/decryption over HTTP control and event sockets above the stock session logic;
3. **Center Display Video, Input Passthrough & Bounded RAM Logging**
   - Decrypts `800×480` H.264 center-display frames directly into the stock OEM decoder/renderer pipeline while forwarding MMI rotary knob and touchpad events back to the iPhone, including cold-boot and live headlight night-mode synchronization;
   - Enforces a `512 KiB` single-backup log rotation cap and 60 s rollup for high-frequency encrypted `/command` and `/feedback` traffic (verified on-car to cut log volume by ~**85%** and keep `/ramdisk` usage near `~2%`).

---

## 3. Separated Full Wireless Audio Relay

Wireless CarPlay streams audio over encrypted UDP/RTP packets subject to wireless link bursts. Our audio relay keeps all channels smooth without modifying OEM Wi‑Fi drivers:

| Audio Stream | Format & Advertisement | Processing Pipeline |
| :--- | :--- | :--- |
| **Main Media (`type=102`)** | 48 kHz **AAC-LC** | Advertised on its own dedicated stream type, decrypted from RTP, decoded via an embedded fixed-point AAC decoder, and fed through a prefilled jitter ring buffer into stock `nvaudio` |
| **Navigation Prompts & Alerts (`type=101`)** | 16 kHz **Opus / PCM** | Advertised separately from main media and decoded independently into the OEM prompt/navigation audio channel |
| **Telephony & Siri Voice (`type=100`)** | 16 kHz **Bidirectional Opus** | Downlink decoded for call/Siri playback; uplink captures vehicle microphone PCM, encodes to Opus, and encrypts back to the iPhone |

**Absorbing Wireless Burst Jitter Without Touching OEM Wi‑Fi Drivers**:
- **Strict Format Separation**: Voice/prompt streams (`type=100/101`) advertise only Opus/PCM while main media (`type=102`) separately advertises AAC-LC, ensuring clean stream negotiation with iOS;
- **Prefill Buffering, Real-Time Priority & Recovery**: Combining initial prefill buffering, elevated real-time audio relay thread scheduling, and automatic buffer-stall recovery absorbs multi-hundred-millisecond Wi‑Fi burst jitter smoothly with zero modifications to the stock Marvell Wi‑Fi driver.
