# Campus Network Design

A network design for a medium-sized company (7 departments, about 26 users), built in Cisco Packet Tracer.

## Design

- Two-tier (collapsed core) topology
- 2 x Cisco 3650 core switches
- 3 x Cisco 2960 access switches and 1 x 2960 server switch, each connected to both cores
- 2911 edge router connected to a simulated ISP

## Technologies

VLANs, Trunking, Rapid PVST+, LACP EtherChannel, Inter-VLAN Routing, HSRP, OSPF, DHCP, DNS, NAT/PAT, ACLs, Port Security, DHCP Snooping, SSH

## Project Status

- [x] Phase 1: Devices, cabling, basic configuration and SSH
- [ ] Phase 2: VLANs, trunks, EtherChannel, STP
- [ ] Phase 3: Inter-VLAN routing, HSRP, OSPF, NAT
- [ ] Phase 4: DHCP, DNS, Web, Wi-Fi
- [ ] Phase 5: Security
- [ ] Phase 6: Failover tests and screenshots

## Repository Structure

| Folder | Content |
|---|---|
| `docs/` | Design document (PDF) |
| `configs/` | Device configurations |
| `packet-tracer/` | Packet Tracer project file |
| `screenshots/` | Topology and test results |

## Known Limitation

The server switch is a single point of failure. In a real network, each server would have two network cards connected to two different switches.

## Note

All passwords in this repository are for lab use only.
