# CCNA Mega Lab - Enterprise Network Implementation

## Overview
This repository contains a fully completed configuration for the CCNA Mega Lab created by Jeremy's IT Lab. The project simulates a comprehensive enterprise network infrastructure featuring a Headquarters (Office A), a Branch Office (Office B), an ISP edge connection, and a centralized Wireless LAN Controller (WLC). 

The goal of this project was to implement and verify end-to-end connectivity, high availability, and security across a multi-layer switching and routing topology.

## Technologies and Protocols Implemented

### Layer 2 Technologies
- VLANs and VTPv2 (VLAN Trunking Protocol)
- DTP (Dynamic Trunking Protocol) disabling
- EtherChannel (LACP and PAgP)
- Rapid PVST+ (Spanning Tree Protocol)
- PortFast and BPDU Guard

### Layer 3 Technologies
- Inter-VLAN Routing
- OSPFv2 (Single-Area)
- HSRPv2 (Hot Standby Router Protocol)
- Static Routing and Floating Static Routes
- DHCP Relay (`ip helper-address`)

### Network Security
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- Standard and Extended Access Control Lists (ACLs)
- SSHv2 configuration

### Network Services
- DHCP Server and DNS configuration
- NTP (Network Time Protocol)
- Syslog
- SNMPv2c (Read-Only)
- FTP (for IOS upgrade procedure)
- Static NAT and Dynamic PAT (NAT Overload)

### Wireless Networking
- Cisco WLC (Wireless LAN Controller) configuration
- Lightweight Access Points (LWAPs)
- WPA2-PSK security implementation

### IPv6
- IPv6 Unicast Routing
- EUI-64 interface addressing
- IPv6 Static Routes

## Topology Architecture
- **Core Layer:** CSW1 & CSW2 (Layer 3 Switches running OSPF)
- **Distribution Layer:** DSW-A1, DSW-A2, DSW-B1, DSW-B2 (Layer 3 Switches providing HSRP gateways and STP Root Bridges)
- **Access Layer:** ASW-A1, ASW-A2, ASW-A3, ASW-B1, ASW-B2, ASW-B3 (Layer 2 Switches supporting security features and end hosts)
- **Edge Layer:** R1 (Router functioning as DHCP Server, NAT device, OSPF ASBR, NTP Master, and FTP Client)
- **Wireless Infrastructure:** WLC1 managing two LWAPs
- **Servers:** SRV1 (providing DNS, Syslog, and TFTP/FTP services)

## Usage Instructions
1. Install Cisco Packet Tracer (version 8.2 or newer is recommended).
2. Clone this repository or download the `.pkt` file provided.
3. Open the `.pkt` file within Cisco Packet Tracer to view and interact with the topology.

## Device Credentials
For testing and verification purposes, the following credentials are configured on the network devices:

- **Enable Secret:** `jeremysitlab`
- **SSH/Console Username:** `cisco`
- **SSH/Console Password:** `ccna`
- **WLC GUI (https://10.0.0.7):** `admin` / `adminPW12`

## Known Limitations
- **WLC DHCP Bug:** As documented in the lab instructions, Cisco Packet Tracer has a simulator limitation where wireless clients cannot successfully lease an IP address from the Wi-Fi DHCP pool. Wireless connectivity is verified via Layer 2 association with the WLC.

## Author
**Djiroun Hiba**
- LinkedIn: https://www.linkedin.com/in/hiba-djiroun-network/
- GitHub: https://github.com/HibaDjir
