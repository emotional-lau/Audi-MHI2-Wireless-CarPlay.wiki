# Bluetooth Discovery & Wi-Fi Handover

**English** | [简体中文](Bluetooth-and-WiFi-Handover)

The first stage of a wireless CarPlay session takes place between **Classic Bluetooth (RFCOMM / iAP2)** and the **factory Wi-Fi access point (`uap0`)**: the head unit advertises wireless CarPlay capability, authenticates paired iPhones via the onboard MFi coprocessor, delivers live Wi-Fi AP credentials, and hands off into the Wi-Fi CarPlay session—all resolved dynamically at runtime with **zero per-vehicle or per-phone hardcoding**.

---

## 1. Runtime Generalization (Zero Hardcoding)

To avoid building per-car static images, all vehicle-specific parameters are discovered dynamically at runtime:

| Runtime Parameter | Resolution Mechanism |
| :--- | :--- |
| **Vehicle Wi-Fi SSID / PSK & AP State** | A lightweight read-only helper queries the head-unit persistence SQLite database and cross-verifies the passphrase against the active AP config using **4096-round PBKDF2-HMAC-SHA1**. If vehicle Wi-Fi is turned off in MMI, the daemon pauses silently and auto-resumes once re-enabled |
| **Local Bluetooth MAC Address** | Queried directly from the local Bluetooth controller after stack initialization (with an early retry window during cold boot) to keep Wi-Fi Vendor IE and iAP2 identity synchronized |
| **Accessory Identification Payload** | Assembled at startup directly from head-unit runtime iAP2 configuration and system descriptor files instead of static compile-time blobs |
| **Wi-Fi Vendor IE Slot** | Automatically probes for a free Custom IE slot, records the allocated index, and removes only its own slot on shutdown so OEM IE slots remain untouched |

---

## 2. Multi-Device Bluetooth Discovery & Security Gating

Instead of locking to a single hardcoded phone address, the Bluetooth extension supports seamless multi-iPhone discovery and switching:

1. **Thread-Safe Peer Enumeration**: Scans active Classic Bluetooth connections under stack lock protection;
2. **Strict Security Gating**: Requires each candidate link to be simultaneously **bonded, authenticated, and encrypted** at the ACL layer before initiating iAP2 probing;
3. **Non-CarPlay Filtering & Tiered Cooldowns**: Peripherals that do not speak CarPlay iAP2 (such as Android phones or accessories) or explicitly reject wireless handover are placed on tiered cooldowns so OEM Bluetooth music/calls remain undisturbed;
4. **Last-Connected Priority + 12-Second Grace Fallback**: Persists the last successfully connected iPhone peer across ignition cycles. On cold boot, it prioritizes the last peer during a 12-second grace window before falling back to other bonded iPhones in range;
5. **Sanitized Peer Name Capture**: Parses the peer device name reported during iAP2 identification, sanitizes UTF-8 sequences and length bounds, and forwards it to System Integrator for display (while keeping raw PII out of logs).

---

## 3. Bluetooth iAP2 Authentication & Handover Sequence

```mermaid
sequenceDiagram
    participant Phone as "iPhone (Bluetooth Paired)"
    participant BT as "Bluetooth Service Extension (btstack)"
    participant Signer as "MFi Signing Helper"
    participant Net as "Wi-Fi IE & Network Daemon"
    participant SI as "System Integrator (SI / DIO)"

    Net->>Net: "Wait for uap0 ready -> One-shot free Vendor IE + Streamlined PF"
    BT->>BT: "Read local BT MAC & assemble runtime accessory identity"
    BT->>Phone: "Advertise extended EIR / Wireless CarPlay SDP"
    Phone-->>BT: "ACL connected & encrypted"
    BT->>Phone: "Open RFCOMM & run iAP2 detection"
    BT->>Signer: "Request OEM MFi certificate & challenge signature"
    Signer-->>BT: "Return hardware coprocessor signature"
    BT->>Phone: "iAP2 auth complete & capture peer name"
    Phone-->>BT: "Request onboard Wi-Fi credentials"
    BT->>Phone: "Deliver dynamic SSID / PSK & launch wireless CarPlay"
    Phone->>Net: "Join vehicle Wi-Fi (uap0) & start Bonjour discovery"
    BT->>SI: "Notify System Integrator to host wireless session"
    Note over BT,Phone: "Once Wi-Fi session is active, gracefully release Classic BT link"
```

---

## 4. Low-Interference Wi-Fi & Firewall Management

To keep the QNX 6.5 network stack (`io-pkt` and the Marvell `uap0` driver) free from unnecessary ioctl contention, the network daemon follows a **one-shot setup, silent session** model:

1. **One-Shot Initialization**: Waits until `uap0` brings up the vehicle AP, injects the CarPlay Vendor IE once, and loads streamlined runtime PF rules;
2. **Streamlined PF Rules**: Without altering `/etc/pf.conf`, applies minimal runtime firewall rules for Bonjour, HAP control/event ports, H.264 video, RTP audio, and control channels while omitting unneeded traffic-shaping queues or active ICMP bounce rules on the wireless interface;
3. **Zero Polling During Active Sessions**: Once the wireless peer attaches and the CarPlay session is active, the daemon stops querying `uap0` and `pfctl` periodically, resetting temporary readiness flags only upon clean session teardown so same-drive reconnects work reliably.
