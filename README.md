# Small Business Enterprise Network

## Project Overview

This project focuses on the design, implementation, and security of a simulated enterprise network using Cisco Packet Tracer. The network is designed to support multiple departments while providing logical network segmentation, centralized network services, controlled communication between departments, and secure network device management.

The purpose of this project is to strengthen my practical networking, IT infrastructure, cybersecurity, and troubleshooting skills while applying concepts covered in the CompTIA Network+ certification.

## Network Topology
![Enterprise Network Topology](screenshots/01-topology/initial-topology.png)

## Technologies and Protocols

The following technologies and protocols include both implemented and planned features of the network.

- Cisco Packet Tracer
- Cisco IOS
- IPv4 and VLSM
- VLANs and IEEE 802.1Q
- Inter-VLAN Routing
- DHCP and DHCP Relay
- DNS
- Access Control Lists (ACLs)
- Network Address Translation (NAT)
- SSH
- Git and GitHub

## Network Segmentation

| VLAN | Department | Subnet |
|---|---|---|
| 10 | IT | 192.168.10.192/28 |
| 20 | HR | 192.168.10.160/27 |
| 30 | Finance | 192.168.10.128/27 |
| 40 | Sales | 192.168.10.0/26 |
| 50 | Guest | 192.168.10.64/26 |
| 60 | Servers | 192.168.10.208/28 |
| 99 | Management | 192.168.10.224/28 |

## Project Objectives

- Design a scalable IPv4 addressing scheme using VLSM.
- Implement network segmentation using VLANs.
- Configure inter-VLAN routing and centralized network services.
- Restrict unauthorized network communication using ACLs.
- Implement secure network device management.
- Verify network functionality through connectivity testing and packet analysis.
- Document configuration procedures and troubleshooting methodologies.

## Documentation

- [IP Addressing and VLSM](documentation/ip-addressing-plan.md)
- [VLAN Configuration](documentation/vlan-configuration.md)
- [Trunking and Inter-VLAN Routing](documentation/trunking-and-routing.md)
- [Command Reference](documentation/command-reference.md)

## Project Status

- [x] Network requirements and physical topology
- [x] IPv4 addressing and VLSM
- [x] Initial Cisco IOS configuration and final verification
- [x] VLANs and access ports
- [x] Trunking and inter-VLAN routing
- [ ] DHCP and DNS
- [ ] ACLs and network segmentation
- [ ] Network hardening
- [ ] Testing and troubleshooting
- [ ] Final documentation

## Author

Jeremiah Registre

B.S. in Computer Science — University of Central Florida
