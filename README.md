# Home Network Segmentation
A budget friendly network segmentation project almost anyone can do at home to keep their network safe in the upcoming age of smart IOT devices.

<img width="864" height="1152" alt="IMG_7533" src="https://github.com/user-attachments/assets/6811a3c0-3ef9-4ee4-9455-4c62ce9b278f" />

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

Repurposing enterprise hardware in a home lab introduces a classic security trade-off: advanced stateful firewalling vs. unpatched firmware.
Why the SRX240 Is Not Placed at the WAN Edge: The Juniper SRX240 (Junos 12.1X46) is End-of-Life and no longer receives vendor security patches. Connecting it directly to the Openreach ONT would expose its PPPoE/IKE/management interfaces to automated internet-wide vulnerability scanners.
Defense-in-Depth Positioning: By keeping the Primary EE Smart Hub at the WAN edge, the internet-facing boundary benefits from automatic ISP security updates. The SRX240 sits strictly on the internal LAN (192.168.1.157), with zero port-forwarding or DMZ exposure from the outside world.
Control-Plane Lockdown: Even if an IoT device on Home-IoT is fully compromised by malware, it cannot reach the SRX240's web or SSH interfaces because host-inbound-traffic on ge-0/0/2 is restricted exclusively to dhcp and ping.

--
## 6. Physical Wiring & Cabling Specification
All inter-device links use direct Cat5e/Cat6 Gigabit Ethernet patch cables. Downstream routers connect strictly via their **yellow LAN switch ports** (never the red WAN port) to avoid triple-NAT loops and rogue DHCP servers.
### Port-to-Port Wiring Matrix 
| Link | Source Device | Source Port | Cable Spec | Destination Device | Destination Port | Link Role & Subnet |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Openreach FTTP ONT** | Optical/LAN Port | Cat6 Ethernet | **Primary EE Smart Hub** | **WAN Port (Red)** | Public Full Fibre WAN (PPPoE) |
| **2** | **Primary EE Smart Hub** | **LAN Port 1 (Yellow)** | Cat5e/Cat6 | **Juniper SRX240** | **`ge-0/0/0`** *(Bottom-Left)* | Upstream Trunk (`192.168.1.157`) |
| **3** | **Juniper SRX240** | **`ge-0/0/2`** *(Bottom-2nd)* | Cat5e/Cat6 | **Legacy EE Hub (AP)** | **LAN Port 1 (Yellow)** | Isolated IoT Trunk (`192.168.20.1`) |

## Physical Layer Engineering Notes
- SRX240 Front-Panel Port Layout: On the SRX240's 16-port Gigabit switch block, ports are arranged in two horizontal rows—even-numbered   interfaces (0/0, 0/2, 0/4...) run along the bottom row, while odd-numbered interfaces (0/1, 0/3, 0/5...) run along the top row. Keeping  both active trunks on the bottom row (ge-0/0/0 and ge-0/0/2) simplifies physical tracing.
- Why Direct Ethernet Over Powerline: HomePlug AV powerline adapters were evaluated for extending the IoT segment across rooms, but a direct Gigabit Ethernet patch cable was selected to eliminate electrical line noise and deliver full multi-hundred-Mbps throughput for 4K streaming on Home-IoT.

## 7. Step-by-Step Deployment Runbook

## Phase A: Primary EE Smart Hub (Main & Guest Networks)
1. **Verify WAN & Main LAN:** Keep the Primary EE Smart Hub connected directly to the Openreach ONT at its default gateway (192.168.1.254), pinning 2.4GHz Wi-Fi to Channel 11.
2. **Activate Isolated Guest Wi-Fi:** Enable Guest Wi-Fi via the EE App (Manage > Broadband > Guest WiFi) or http://192.168.1.254, establishing the isolated 10.100.100.0/24 visitor network.
3. **Lock SRX240 DHCP Reservation:** Once the SRX240 is online, navigate to http://192.168.1.254 → Connected Devices → select SRX240 (192.168.1.157) → toggle "Always use this IP address" to ON.

## Phase B: Repurposed Legacy EE Hub (Home-IoT Bridged Access Point)
Perform all steps via a direct wired Ethernet connection to the legacy hub before connecting it to the Juniper SRX240:
1. **Factory Reset:** While powered on, hold the recessed Reset pinhole for 10–15 seconds until the front LED flashes, then wait 2–3 minutes for full reboot to purge all historical client bindings.
2. **Configure Dedicated IoT SSID:**
- Disable Wi-Fi on the configuration laptop, browse to http://192.168.1.254, and open Wireless.
- Rename the SSID to Home-IoT, configure a strong WPA2 password, pin 2.4GHz to Channel 1(leaving 5GHz enabled), and disable any secondary Guest/Compatible Wi-Fi broadcasts.
3. **Assign Static IoT Management IP & Disable DHCP:**
- Navigate to Advanced Settings > My Network > IPv4 Configuration.
- Update the Hub IP (192.168.20.2) and DHCP pool (192.168.20.50 – 192.168.20.200) simultaneously, click Save, and log back in at http://192.168.20.2.
- Toggle DHCP Server to OFF and save so the Juniper SRX240 acts as the sole DHCP authority on 192.168.20.0/24.

## Phase C: Juniper SRX240 Firewall Configuration (Junos OS)
1. **Hardware Factory Wipe:** Hold the front-panel RESET CONFIG pinhole for ~7–15 seconds until the STATUS LED turns solid amber, then wait 2–3 minutes until it returns to solid green.
2. **Base Setup via J-Web (IE Compatibility Mode):**
- Connect via Ethernet to https://192.168.1.1 using Microsoft Edge in Internet Explorer Compatibility Mode (edge://settings/defaultBrowser).
- Configure hostname (SRX240), root password, Upstream Interface ge-0/0/0 (Internet zone, Dynamic DHCP), Internal Interface ge-0/0/2 (Internal zone, 192.168.20.1/24, DHCP pool 192.168.20.50–200), Source NAT (Internal -> Internet), and enable management protocols (HTTPS, SSH) exclusively on the Internet zone.
3. **Address Book, Lateral Block Policy & System Resilience (Junos CLI):**
SSH into the reserved upstream IP (ssh root@192.168.1.157) from the trusted Main network and apply the segmentation policies:
```junos
cli
configure

## 1.Define the Main Trusted LAN subnet in the Internet zone address book
set security zones security-zone Internet address-book address MAIN-NET 192.168.1.0/24
2. Create the lateral-movement block policy (IoT -> Main LAN)
set security policies from-zone Internal to-zone Internet policy BLOCK-MAIN-NETWORK match source-address any destination-address MAIN-NET application any
set security policies from-zone Internal to-zone Internet policy BLOCK-MAIN-NETWORK then deny
3. Insert DENY policy at Sequence 1 (above the default outbound PERMIT policy)
insert security policies from-zone Internal to-zone Internet policy BLOCK-MAIN-NETWORK before policy All_Internal_Internet
4. Commit active configuration and exit configuration mode
commit and-quit
5. Persist rescue configuration and autorecovery state to flash
request system configuration rescue save
request system autorecovery state save
```
(See srx240-iot-segmentation.conf in this repository for the full sanitized configuration hierarchy.)

## 8. Verification & Security Testing Matrix
| Test ID | Segment Tested | Test Procedure | Expected Behavior | Result |
| :--- | :--- | :--- | :--- | :--- |
| **TEST-01** | **IoT (`Home-IoT`)** | Connect client to `Home-IoT` SSID and inspect IPv4 lease | Assigned IP in `192.168.20.50–200`, Gateway `192.168.20.1` | **PASS** |
| **TEST-02** | **IoT (`Home-IoT`)** | Stream 4K HDR video and browse external web from `192.168.20.x` | Full WAN throughput via Source NAT (`ge-0/0/2` to `ge-0/0/0`) | **PASS** |
| **TEST-03** | **IoT to Main Block** | Disable mobile data on phone on `Home-IoT`; browse to `http://192.168.1.254` | Connection dropped by `BLOCK-MAIN-NETWORK` (Seq 1) | **PASS** |
| **TEST-04** | **IoT Control Plane** | Attempt SSH/HTTPS to `192.168.20.1` from `Home-IoT` client | Connection refused (`host-inbound-traffic` disabled on `Internal`) | **PASS** |
| **TEST-05** | **Guest Isolation** | Connect client to Guest Wi-Fi (`10.100.100.x`); test WAN and `192.168.1.254` | Internet accessible; Main LAN (`192.168.1.0/24`) unreachable | **PASS** |

## 9. Troubleshooting & Engineering Lessons Learned
- **Legacy J-Web Password Submission Bug (Missing mandatory statement: 'root-authentication'):** Modern Chromium-based browsers fail to submit the password hash in Junos 12.1X46 J-Web setup wizards. Resolution: Enable Internet Explorer mode in Microsoft Edge (edge://settings/defaultBrowser) before completing the setup wizard.
- **Junos CLI Protocol Restrictions:** Junos blocks root login over Telnet by default and blocks root over SSH until a root password is committed. Once initialized via J-Web IE mode, ssh root@192.168.1.157operates normally.
- **Address Book Requirement in Security Policies:** Junos rejects raw CIDR blocks (192.168.1.0/24) directly inside policy destination-address fields; subnets must first be defined inside the destination zone's address-book (MAIN-NET).
EE Hub IP & DHCP Validation: Changing the LAN IP on an EE Hub (192.168.20.2) fails unless the DHCP start/end range is updated to match the new subnet before disabling the DHCP server.
- **Post-Reset Minor Amber Alarm:** A persistent amber ALARM LED after factory reset (Autorecovery information needs to be saved) is cleared cleanly via request system autorecovery state save.
- **Cross-VLAN Media Casting Trade-off:** Because Main (192.168.1.x) and Home-IoT (192.168.20.x) are isolated at Layer 3 without an mDNS reflector, mobile casting (AirPlay/Chromecast) requires temporarily joining Home-IoT from the mobile device, while physical remotes and cloud apps work seamlessly.

## 10. Power-Outage Recovery Behavior
- **All configurations are committed to non-volatile flash (/config/juniper.conf.gz) alongside the saved rescue image (/config/rescue.conf.gz), enabling completely unattended recovery after a power loss:**
- 1. 0–2 Minutes: Openreach ONT, Primary EE Smart Hub (Main + Guest), and Legacy EE Hub (Home-IoTAP) boot and restore Wi-Fi broadcasts automatically.
- 2. 3–4 Minutes: Juniper SRX240 completes Junos OS initialization, re-acquires 192.168.1.157 via DHCP reservation from the Primary EE Smart Hub, loads all security zones and policies, and restores Home-IoTWAN connectivity with zero manual intervention.


