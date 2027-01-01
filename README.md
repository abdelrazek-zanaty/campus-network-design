# Campus Network Design

I designed and built a network for a medium-sized company in Cisco Packet Tracer. It has 7 departments (about 26 users, 21 PCs in the lab), staff and guest Wi-Fi, and redundant core switches.

![Topology](screenshots/phase-1.png)

## Design

- Two-tier (collapsed core) topology
- 2 x Cisco 3650 core switches
- 3 x Cisco 2960 access switches and 1 x 2960 server switch, each connected to both cores
- 2911 edge router connected to a simulated ISP
- DHCP, DNS and Web servers

## VLANs

| VLAN | Name | Subnet |
|---|---|---|
| 10 | Management | 192.168.10.0/24 |
| 20 | IT | 192.168.20.0/24 |
| 30 | HR | 192.168.30.0/24 |
| 40 | Finance | 192.168.40.0/24 |
| 50 | Sales | 192.168.50.0/24 |
| 60 | Marketing | 192.168.60.0/24 |
| 70 | Procurement | 192.168.70.0/24 |
| 80 | Servers | 192.168.80.0/24 |
| 90 | Staff Wi-Fi | 192.168.90.0/24 |
| 99 | Network Management | 192.168.99.0/24 |
| 100 | Guest Wi-Fi | 192.168.100.0/24 |

## Technologies

VLANs, Trunking, Rapid PVST+, LACP EtherChannel, Inter-VLAN Routing, HSRP, OSPF, DHCP with relay, DNS, NAT/PAT, ACLs, Port Security, DHCP Snooping, SSH

## Test Results

| Test | Result |
|---|---|
| Communication between departments | Works |
| Internet access through NAT | Works |
| DHCP, DNS and web page | Works |
| Guest access to internal servers | Blocked |
| Guest access to the internet | Works |
| SSH from IT | Allowed |
| SSH from other departments | Refused |
| Core-SW1 failure | Core-SW2 took over, 2 ping replies lost |

### Failover

![Ping during failover](screenshots/phase-6-ping.png)

![HSRP on Core-SW2](screenshots/phase-6-standby.png)

## Project Status

- [x] Phase 1: Devices, cabling, basic configuration and SSH
- [x] Phase 2: VLANs, trunks, EtherChannel, STP
- [x] Phase 3: Inter-VLAN routing, HSRP, OSPF, NAT
- [x] Phase 4: DHCP, DNS, Web, Wi-Fi
- [x] Phase 5: Security
- [x] Phase 6: Failover tests and screenshots

## Repository Structure

| Folder | Content |
|---|---|
| `docs/` | Design document (PDF) |
| `configs/` | Configuration commands for each phase |
| `packet-tracer/` | Packet Tracer project file |
| `screenshots/` | Topology and test results |

## Known Limitations

- The server switch, the edge router and the ISP link are single points of failure.
- In a real network, each server would have two network cards connected to two different switches.

## Note

All passwords in this repository are for lab use only.
