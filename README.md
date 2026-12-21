# Medium_Enterprise_Network_Project
Enterprise network simulation in Cisco Packet Tracer featuring a Layer 3 Core Switch (SVIs) for Inter-VLAN routing across IT, HR &amp; Management, centralized DHCP Relay, an Edge Router (routed port &amp; default route), and Layer 2 hardening with Port Security (Sticky MAC), STP PortFast &amp; BPDU Guard.
# Medium Enterprise Network Design & Security

An intermediate enterprise network simulation built in **Cisco Packet Tracer**, upgraded from a basic Router-on-a-Stick topology to a scalable **Layer 3 Core Switch** architecture with centralized DHCP services, Edge Router integration, and Layer 2 port hardening.

## Topology & Devices
- **Core Switch:** Cisco Catalyst `3560-24PS` (`Core-Switch`)
- **Access Switch:** Cisco Catalyst `2960-24TT` (`S1`)
- **Edge Router:** Cisco `2911` (`R1`)
- **Server:** `Server0` (DHCP Server connected to `S1` port `Fa0/4`)
- **End Devices:** `IT-PC`, `HR-PC`, `Management-PC`

## VLAN & IP Addressing Plan

| VLAN | Department | Network | Gateway (SVI) | DHCP Pool | DHCP Range Start |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 10 | IT | `192.168.10.0/24` | `192.168.10.1` | `Company_Network` | `192.168.10.100` |
| 20 | HR | `192.168.20.0/24` | `192.168.20.1` | `HR_POOL` | `192.168.20.100` |
| 30 | Management | `192.168.30.0/24` | `192.168.30.1` | `MGMT_POOL` | `192.168.30.100` |

- **DHCP Server (`Server0`):** `192.168.10.100` (DNS: `8.8.8.8`, Max Users per pool: `50`)
- **Routed Uplinks (`Core-Switch` ↔ `R1`):** `10.0.0.0/30`
  - `Core-Switch` `Gig0/1`: `10.0.0.1/30`
  - `R1` `Gig0/0`: `10.0.0.2/30`
- **Core-to-Access Trunk:** `Core-Switch` `Gig0/2` ↔ `S1` `Gig0/1`

## Key Configurations Implemented
- **Inter-VLAN Routing (SVIs):** Enabled `ip routing` on `Core-Switch` and configured virtual interfaces for VLANs 10, 20, and 30.
- **DHCP Relay:** Configured `ip helper-address 192.168.10.100` on VLAN SVIs so all departments receive dynamic IP addresses from `Server0`.
- **Edge Routing:** Configured `Core-Switch` `Gig0/1` as a routed port (`no switchport`) with a default static route (`0.0.0.0/0` → `10.0.0.2`) pointing to `R1`.
- **Layer 2 Security (`S1` ports `Fa0/2 - 4`):**
  - Enabled **STP PortFast** and **BPDU Guard** to protect against unauthorized switches and bridging loops.
  - Enabled **Port Security** (`maximum 1`, `violation restrict`, `mac-address sticky`).

## Verification Commands
- `show cdp neighbors`
- `show ip route`
- `show ip interface brief`
- End-to-end `ping` tests across VLANs and to the edge router (`10.0.0.2`).
