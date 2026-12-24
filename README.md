# HomeNetworkSegmentation
A budget friendly network segmentation project almost anyone can do at home to keep their network safe in the upcoming age of smart IOT devices.

# Zero-Budget Home Network Segmentation: Main, Guest & IoT Architecture

An end-to-end network engineering and security runbook detailing how a flat residential Wi-Fi network was segmented into **three distinct, isolated security zones** (**Main**, **Guest**, and **IoT**) using repurposed enterprise and ISP hardware—at **£0 hardware cost**.

---

## 1. Executive Summary & The Flat-Network Problem

In a standard residential setup, every connected endpoint—work laptops, personal smartphones, gaming consoles, smart TVs, voice assistants, and low-cost smart plugs—resides within a single flat Layer 2 broadcast domain (`192.168.1.0/24`). 

This flat topology creates severe lateral-movement risk:
* **Unpatched IoT Exposure:** Consumer IoT devices frequently run outdated embedded Linux kernels, receive infrequent firmware updates, and rely on third-party cloud integrations.
* **Unrestricted Lateral Visibility:** Without segmentation, a single compromised smart plug or streaming stick can ARP-scan the entire local subnet, probe SMB/SSH ports on personal workstations, and attempt brute-force or exploit attacks against the primary router's management interface (`192.168.1.254`).
* **Visitor & BYOD Risk:** Unmanaged guest phones and laptops carry unknown malware states and should never share broadcast visibility with trusted household storage or personal devices.

### Solution Overview
By combining an actively patched **Primary EE Smart Hub**, an End-of-Life **Juniper Networks SRX240** enterprise firewall (deployed safely behind the ISP edge), and a **Repurposed Legacy EE Hub** operating as a Layer 2 wireless bridge, the network is divided into **three isolated trust tiers** without purchasing new equipment.

---

## 2. Deep Dive: The Three-Tier Network Segmentation Model

Each network segment is engineered with a specific trust level, IP addressing scheme, DHCP authority, wireless RF strategy, and inter-zone access policy.

### Tier 1: Main Trusted Network (`192.168.1.0/24`)
* **Purpose & Trust Level:** High-trust zone reserved strictly for personal and professional endpoints requiring full network performance and administrative visibility.
* **Target Endpoints:** Work laptops, personal smartphones, desktop workstations, gaming consoles, and trusted local storage.
* **Infrastructure Host:** Primary EE Smart Hub (connected directly to the Openreach FTTP ONT).
* **Addressing & DHCP:**
  * **Subnet / CIDR:** `192.168.1.0/24`
  * **Gateway & DNS:** `192.168.1.254`
  * **DHCP Reservation:** `192.168.1.157` is statically reserved via MAC binding for the upstream interface (`ge-0/0/0`) of the Juniper SRX240 so administrative SSH/J-Web access remains deterministic.
* **Wireless Configuration:** Dual-band 2.4GHz (pinned to **Channel 11**) and 5GHz Wi-Fi.
* **Access & Control Capabilities:**
  * Full, unrestricted outbound WAN access over Full Fibre PPPoE.
  * Authorized to administer the Primary EE Smart Hub (`192.168.1.254`), the Juniper SRX240 firewall (`192.168.1.157`), and the repurposed IoT Access Point (`192.168.20.2`).
  * Completely shielded from unsolicited inbound connections originating from either the Guest or IoT networks.

---

### Tier 2: Guest Network (`10.100.100.0/24`)
* **Purpose & Trust Level:** Untrusted, temporary-access zone for visiting friends, family, contractors, and unmanaged BYOD devices.
* **Target Endpoints:** Visitor smartphones, tablets, and external laptops.
* **Infrastructure Host:** Primary EE Smart Hub (native hardware/firmware Guest SSID isolation).
* **Addressing & DHCP:**
  * **Subnet / CIDR:** `10.100.100.0/24` (separate RFC 1918 Class A private space distinct from both Main and IoT).
  * **Gateway:** `10.100.100.1`
* **Access & Isolation Policy:**
  * **WAN Access:** Permitted (internet browsing, messaging, and streaming).
  * **Main Network (`192.168.1.0/24`):** **Blocked** — Guest clients cannot discover, ping, or connect to trusted household devices or `192.168.1.254`.
  * **IoT Network (`192.168.20.0/24`):** **Isolated** — Guest clients sit outside the Juniper SRX240's upstream routing path and cannot reach `Home-IoT` endpoints.
  * **Client-to-Client Isolation:** Guest wireless clients are isolated from probing one another on the same SSID.

---

### Tier 3: Dedicated IoT & Media Network (`192.168.20.0/24`)
* **Purpose & Trust Level:** Low-trust, internet-only containment zone designed to isolate "chatty" or infrequently patched smart devices while still providing high-throughput WAN connectivity.
* **Target Endpoints:** Amazon Fire TV Stick, Smart TVs (4K streaming), smart plugs, smart bulbs, thermostats, robot vacuums, and voice assistants.
* **Infrastructure Hosts:**
  * **Layer 3 Gateway & Stateful Firewall:** Juniper SRX240 (`192.168.20.1/24` on `ge-0/0/2`).
  * **Layer 2 Wireless Bridge (AP):** Repurposed Legacy EE Hub (`192.168.20.2`, local DHCP server disabled, broadcasting SSID `Home-IoT`).
* **Addressing & DHCP:**
  * **Subnet / CIDR:** `192.168.20.0/24`
  * **Gateway:** `192.168.20.1` (Juniper SRX240 `Internal` zone interface)
  * **DHCP Pool:** `192.168.20.50` – `192.168.20.200` (served directly by Junos DHCP, cleanly leaving `.1` for the firewall and `.2` for the bridged AP).
* **Wireless Configuration:**
  * Dedicated SSID **`Home-IoT`**.
  * 2.4GHz pinned to **Channel 1** (non-overlapping with Channel 11 on the Main hub) for legacy smart plugs/sensors, alongside active **5GHz** for multi-stream 4K HDR media playback.
* **Access & Firewall Enforcement:**
  * **WAN Access:** Permitted via interface-based Source NAT (`Internal` -> `Internet`), translating `192.168.20.x` sessions out through `192.168.1.157`.
  * **Main Network (`192.168.1.0/24`):** **Explicitly Denied (Policy Sequence 1)** — Any packet from `192.168.20.0/24` targeting `192.168.1.0/24` is immediately dropped by the SRX240 before reaching the Main LAN.
  * **Firewall Control Plane (`192.168.20.1`):** Hardened — `HTTPS`, `SSH`, and `Telnet` are stripped from `host-inbound-traffic` on the `Internal` zone, allowing *only* `DHCP` and `PING`.

---

## 3. Master Comparison Matrix & Traffic Flow Rules

### Network Segment Comparison

| Attribute | Main Network | Guest Network | IoT Network (`Home-IoT`) |
| :--- | :--- | :--- | :--- |
| **SSID Name** | Primary EE Wi-Fi | Primary EE Guest Wi-Fi | `Home-IoT` |
| **Subnet / CIDR** | `192.168.1.0/24` | `10.100.100.0/24` | `192.168.20.0/24` |
| **Default Gateway** | `192.168.1.254` | `10.100.100.1` | `192.168.20.1` (SRX240) |
| **DHCP Authority** | Primary EE Smart Hub | Primary EE Smart Hub | Juniper SRX240 |
| **2.4GHz Wi-Fi Channel** | Channel 11 | Shared w/ Primary Hub | Channel 1 (Non-overlapping) |
| **5GHz Wi-Fi Support** | Yes | Yes | Yes (4K Streaming Ready) |
| **Internet (WAN) Access** | Direct (PPPoE) | Direct (Isolated NAT) | Double-NAT via SRX240 |
| **Can Reach Main LAN?** | Yes | **No** | **No (Blocked by SRX Policy)** |
| **Can Administer Routers?** | Yes (`.1.254`, `.1.157`, `.20.2`) | **No** | **No** |

### Inter-Zone Traffic Matrix

| Source \ Destination | Public Internet (WAN) | Main Network (`192.168.1.0/24`) | Guest Network (`10.100.100.0/24`) | IoT Network (`192.168.20.0/24`) | SRX240 Admin (`SSH`/`HTTPS`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Main (`192.168.1.x`)** | **ALLOW** | **ALLOW** | BLOCK | **ALLOW** *(via `192.168.1.157`)* | **ALLOW** |
| **Guest (`10.100.100.x`)** | **ALLOW** | **BLOCK** | BLOCK *(Client Isolation)* | **BLOCK** | **BLOCK** |
| **IoT (`192.168.20.x`)** | **ALLOW** *(NAT)* | **DENY** *(Seq 1 Rule)* | **BLOCK** | **ALLOW** *(Local L2)* | **BLOCK** *(Zone Hardened)* |

---

## 4. Logical & Physical Architecture Diagrams

### Visual Topology Diagram

```mermaid
flowchart TD
    ONT["Openreach Full Fibre ONT (Wall Box)"] -->|Cat6 Ethernet - WAN PPPoE| MAIN_HUB["Primary EE Smart Hub<br/>Gateway: 192.168.1.254<br/>Auto-Patched ISP Edge"]
    
    MAIN_HUB -->|Wi-Fi 2.4GHz Ch 11 + 5GHz| MAIN_NET["TIER 1: Main Trusted Network<br/>192.168.1.0/24<br/>Work Laptops, Phones, Consoles"]
    MAIN_HUB -->|Isolated Guest SSID| GUEST_NET["TIER 2: Guest Network<br/>10.100.100.0/24<br/>Visitor Internet Only"]
    MAIN_HUB -->|Yellow LAN Port -> ge-0/0/0| SRX["Juniper SRX240 Firewall<br/>Upstream IP: 192.168.1.157 (Reserved)<br/>IoT Gateway: 192.168.20.1/24"]
    
    SRX -->|ge-0/0/2 -> Yellow LAN Port| IOT_AP["Repurposed Legacy EE Hub (Bridged AP)<br/>Static IP: 192.168.20.2 | DHCP: OFF<br/>SSID: Home-IoT (2.4GHz Ch 1 + 5GHz)"]
    IOT_AP -->|Wireless| IOT_DEV["TIER 3: IoT & Media Network<br/>192.168.20.50 - 192.168.20.200<br/>Fire Stick, Smart TV, Plugs, Bulbs"]

    style MAIN_NET fill:#1e3a5f,stroke:#4a90e2,color:#fff
    style GUEST_NET fill:#2d4a3e,stroke:#50b88e,color:#fff
    style IOT_DEV fill:#5c3a21,stroke:#e28743,color:#fff
    style SRX fill:#3b2d54,stroke:#9b72cf,color:#fff
```

### Packet Flow Walkthrough (IoT Device -> Internet vs. Main LAN)
1. **IoT Endpoint (`192.168.20.55`)** sends an outbound packet over Wi-Fi to the **Legacy EE Hub (`192.168.20.2`)**.
2. Because the Legacy EE Hub has DHCP disabled and connects via a **LAN switch port**, it acts as a transparent Layer 2 bridge, forwarding the frame directly into **Juniper SRX240 `ge-0/0/2` (`192.168.20.1`)**.
3. The Juniper SRX240 evaluates stateful security policies from zone `Internal` to zone `Internet` top-to-bottom:
   * **Case A (Lateral Probe to Main LAN, e.g., `192.168.1.254`):** Matches **Policy Sequence 1 (`BLOCK-MAIN-NETWORK`)** targeting address-book object `MAIN-NET` (`192.168.1.0/24`) → **Packet silently dropped**.
   * **Case B (Legitimate Cloud/Streaming Traffic, e.g., `8.8.8.8` or Netflix):** Bypasses Policy 1, matches **Policy Sequence 2 (`All_Internal_Internet`)** → Source-NATted to `192.168.1.157` on `ge-0/0/0` → forwarded to the **Primary EE Smart Hub (`192.168.1.254`)**, which NATs it to the public WAN IP.

---
## 5. Threat Model & End-of-Life (EoL) Mitigation Strategy
