# 🌐 CCNA 200-301 Mega Lab — Complete Enterprise Network Implementation



A complete, end-to-end enterprise network built and configured in **Cisco Packet Tracer** based on **Jeremy’s IT Lab CCNA 200-301 Mega Lab**. Designed as a multi-site campus capstone, this project integrates every major CCNA 200-301 domain—hierarchical Layer 2/Layer 3 switching, dual-ISP routing, first-hop redundancy, IPv4/IPv6 dual-stack connectivity, centralized network services, enterprise WLANs, and layered infrastructure security—into a single interoperable production-style topology.

## completion score
![Completion](records/completion_score.png)
---

## 📸 Topology & Demo

### Network Topology
![topology](records/topology.png)

### Lab Walkthrough / Verification Demo
![Lab Walkthrough Demo](records/completed_lab.gif)

---

##  Enterprise Architecture & Device Inventory

The network follows a **three-tier hierarchical campus architecture** (Core, Distribution, Access) connecting two branch/campus offices (**Office A** and **Office B**) to a dual-ISP WAN edge:

| Tier / Role | Device Hostnames | Platform | Key Responsibilities |
| :--- | :--- | :--- | :--- |
| **WAN Edge** | `R1` | Cisco ISR Router | Dual-ISP static/floating default routes, Static NAT & pool-based Dynamic PAT, OSPF ASBR, centralized DHCP server, IPv6 edge routing |
| **Core Layer** | `CSW1`, `CSW2` | Catalyst 3650 (L3) | High-speed Layer 3 backbone, OSPF Area 0 transit, Layer 3 EtherChannel (`Port-channel1`) |
| **Distribution (Office A)** | `DSW-A1`, `DSW-A2` | Catalyst 3650 (L3) | Inter-VLAN routing (SVIs), HSRPv2 active/standby gateways, Rapid PVST+ Root Bridges, PAgP EtherChannel, inbound extended ACLs |
| **Distribution (Office B)** | `DSW-B1`, `DSW-B2` | Catalyst 3650 (L3) | Inter-VLAN routing (SVIs), HSRPv2 active/standby gateways, Rapid PVST+ Root Bridges, LACP EtherChannel |
| **Access Layer** | `ASW-A1`–`A3`, `ASW-B1`–`B3` | Catalyst 2960 (L2) | Access/voice VLAN assignment, PortFast, BPDU Guard, Port Security, DHCP Snooping, Dynamic ARP Inspection |
| **Wireless** | `WLC1`, `LAP1`, `LAP2` | Cisco WLC + LWAPs | Centralized CAPWAP controller, dynamic VLAN 40 interface (`10.6.0.4`), WPA2-PSK (AES) corporate WLAN |
| **Servers** | `SRV1` (`10.5.0.4`) | Enterprise Server | Internal DNS, NTP master/server, Syslog collector, SNMP manager, FTP/TFTP server |

---

##  IPv4 & VLAN Addressing Plan

| Site / Segment | VLAN ID | VLAN Name | IPv4 Subnet | HSRP Virtual IP | Purpose & Policies |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Office A — Mgmt** | `99` | `Management` | `10.0.0.0/28` | `10.0.0.1` | Switch, WLC (`10.0.0.7`), and LWAP management (`Option 43: 10.0.0.7`) |
| **Office A — Data** | `10` | `PCs` | `10.1.0.0/24` | `10.1.0.1` | User workstations; filtered via `OfficeA_to_OfficeB` inbound ACL |
| **Office A — Voice** | `20` | `Phones` | `10.2.0.0/24` | `10.2.0.1` | VoIP IP phones (`switchport voice vlan 20`) |
| **Office A — Wireless** | `40` | `Wi-Fi` | `10.6.0.0/24` | `10.6.0.1` | Wireless clients; `WLC1` dynamic interface (`10.6.0.4`) |
| **Office B — Mgmt** | `99` | `Management` | `10.0.0.16/28` | `10.0.0.17` | Office B switch and LWAP management (`Option 43: 10.0.0.7`) |
| **Office B — Data** | `10` | `PCs` | `10.3.0.0/24` | `10.3.0.1` | Office B user workstations |
| **Office B — Voice** | `20` | `Phones` | `10.4.0.0/24` | `10.4.0.1` | Office B VoIP IP phones |
| **Office B — Servers** | `30` | `Servers-VLAN` | `10.5.0.0/24` | `10.5.0.1` | Enterprise services (`SRV1` at `10.5.0.4`) |
| **Transit / Native** | `1000` | `Native` | — | — | Dedicated 802.1Q trunk native VLAN (VLAN hopping mitigation) |

---

##  Part-by-Part Implementation Breakdown

### Part 1 — Initial Device Setup & Hardening
* Configured device hostnames across all routers, core switches, distribution switches, and access switches.
* Enabled privileged EXEC protection using **Type 9 (`scrypt`)** hashing (`enable algorithm-type scrypt secret jeremysitlab`) on IOS-XE Catalyst 3650 platforms and **Type 5 (MD5)** hashing (`enable secret jeremysitlab`) on `R1` and Catalyst 2960 switches.
* Created local administrative user `cisco` (secret `ccna`) and hardened console/VTY lines with `login local`, `exec-timeout 30`, and `logging synchronous`.

### Part 2 — VLANs, VTP, Trunking & Layer 2 EtherChannel
* Configured VTP domain `Jeremy's IT Lab` (VTPv2) with distribution switches acting as VTP servers and access switches as VTP clients.
* Provisioned VLANs `10` (`PCs`), `20` (`Phones`), `30` (`Servers-VLAN`), `40` (`Wi-Fi`), `99` (`Management`), and `1000` (`Native`).
* Configured hardcoded 802.1Q trunks (`switchport mode trunk`, `switchport nonegotiate`) with native VLAN `1000` and strict per-office allowed VLAN pruning (`10,20,40,99` in Office A; `10,20,30,99` in Office B).
* Bundled inter-switch distribution uplinks into **Layer 2 EtherChannels (`Port-channel1`)** using **PAgP** in Office A and **LACP** in Office B.
* Configured access/voice ports for PCs, IP phones, and LWAPs, and administratively shut down all unused switch ports.

### Part 3 — Spanning Tree Protocol (Rapid PVST+)
* Enabled `spanning-tree mode rapid-pvst` across all switches.
* Load-balanced root bridges per VLAN across distribution pairs (`priority 0` primary / `priority 4096` secondary on `DSW-A1`/`DSW-A2` and `DSW-B1`/`DSW-B2`).
* Enabled `spanning-tree portfast` and `spanning-tree bpduguard enable` on all host-facing access ports to accelerate convergence and prevent rogue switch loops.

### Part 4 — Layer 3 Addressing, EtherChannel & HSRPv2
* Configured point-to-point `/30` routed interfaces (`no switchport`) across `R1`, `CSW1`, `CSW2`, and all four distribution switches, plus `/32` Loopback0 router-ID interfaces.
* Configured a **Layer 3 EtherChannel (`Port-channel1`)** between `CSW1` (`10.0.0.41/30`) and `CSW2` (`10.0.0.42/30`).
* Deployed **HSRPv2 (`standby version 2`)** across `Vlan10`, `Vlan20`, `Vlan30`, `Vlan40`, and `Vlan99` with active gateway priority `105`, `preempt`, and load-sharing between distribution pairs.

### Part 5 — Static & Dynamic Routing (OSPFv2)
* Configured **OSPF Process 1, Area 0** across `R1`, Core, and Distribution switches with manual Loopback0 router IDs and exact wildcard `0.0.0.0` network statements.
* Set `ip ospf network point-to-point` on all physical transit links to eliminate DR/BDR election overhead (retaining default broadcast mode on the Core Layer 3 Port-Channel).
* Configured passive interfaces on all Loopback0 interfaces and client-facing SVIs (keeping Management `Vlan99` active).
* Configured dual-ISP default routes on `R1` (primary static default route + floating static backup route with `AD + 1`) and redistributed default routing into OSPF via `default-information originate`.

### Part 6 — Enterprise IP Services (DHCP, DNS, NTP, SNMP, Syslog, SSH, NAT, LLDP)
* **DHCP (`R1`):** Configured 7 DHCP pools (`A-Mgmt`, `A-PC`, `A-Phone`, `B-Mgmt`, `B-PC`, `B-Phone`, `Wi-Fi`) with first-10-host exclusions, DNS (`10.5.0.4`), domain `jeremysitlab.com`, **Option 43 (`10.0.0.7`)** for WLC discovery, and `ip helper-address 10.0.0.76` on distribution SVIs.
* **DNS, NTP, Syslog & SNMP:** Configured `SRV1` (`10.5.0.4`) for internal DNS resolution, authenticated NTP synchronization, centralized Syslog logging, and read-only SNMPv2c (`snmp-server community SNMPSTRING RO`).
* **SSHv2 & Discovery:** Generated RSA keys (`crypto key generate rsa`), enforced **SSH version 2** on VTY lines, disabled CDP globally (`no cdp run`), and enabled **LLDP** (`lldp run`).
* **NAT/PAT (`R1`):** Configured Static NAT for external server publishing and pool-based Dynamic PAT (`ip nat inside source list ... pool ... overload`) for internal internet access.

### Part 7 — Infrastructure & Layer 2 Security
* **Extended ACL (`OfficeA_to_OfficeB`):** Applied inbound on `DSW-A1` and `DSW-A2` `Vlan10` to permit ICMP diagnostics while denying IP traffic between Office A (`10.1.0.0/24`) and Office B (`10.3.0.0/24`) workstations.
* **Port Security:** Enabled sticky MAC learning (`switchport port-security mac-address sticky`), max MAC limits (`1` or `2`), and `violation restrict` on access ports.
* **DHCP Snooping:** Enabled per-office VLANs (`10,20,40,99` and `10,20,30,99`) with `no ip dhcp snooping information option`, trusted trunk uplinks, and `ip dhcp snooping limit rate 15` on untrusted access ports.
* **Dynamic ARP Inspection (DAI):** Enabled DAI across user VLANs with `src-mac dst-mac ip` packet validation and trusted trunk uplinks.

### Part 8 — IPv6 Addressing & Routing
* Configured IPv6 global unicast addresses across router, core, and distribution interfaces alongside static and default IPv6 routing.

### Part 9 — Enterprise Wireless (`WLC1`)
* Configured dynamic interface `Wi-Fi` on **VLAN 40** (`10.6.0.4/24`, Gateway `10.6.0.1`, Primary DHCP `10.0.0.76`) via the WLC web management interface (`https://10.0.0.7`).
* Created and enabled WLAN ID `1` (`SSID: Wi-Fi`) mapped to the `Wi-Fi` interface with **WPA2-PSK (AES)** security (`cisco123`) and verified CAPWAP association of `LAP1` and `LAP2`.

---



 Verification & Lab Score

• Key Verification Commands:

	• show ip ospf neighbor & show ip route — Full OSPF Area 0 convergence and ASBR external default route propagation

	• show standby brief — Active/Standby HSRPv2 gateway state across all office SVIs

	• show etherchannel summary — Layer 2 (PAgP/LACP) and Layer 3 port-channel bundle status (SU/RU)

	• show ip dhcp pool & show ip dhcp binding — Active DHCP leases across Office A/B management and client pools

	• show ip dhcp snooping & show ip arp inspection — Access-layer security enforcement

	• show ip nat translations — Active Static NAT and Dynamic PAT sessions on R1



### lab screenshots
![instruction page](records/instruction_page.png)
![lab_config 1](records/lab_config_1.png)
![lab_config 2](records/lab_config_2.png)


Credits & References

• Original Lab Design & Course: Jeremy’s IT Lab — Free CCNA 200-301 Complete Course
