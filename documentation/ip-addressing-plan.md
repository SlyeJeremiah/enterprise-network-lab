# IP Addressing Plan

## Overview

The internal network uses the private IPv4 address block 192.168.10.0/24. Variable Length Subnet Masking (VLSM) was used to divide the network into smaller subnets based on the host requirements of each department while minimizing unnecessary address allocation.

Each VLAN is assigned its own subnet, with the first usable IP address reserved for its default gateway.

## Internal Subnet Allocation

| VLAN | Department | Network | Subnet Mask | Default Gateway | Broadcast |
|---|---|---|---|---|---|
| 10 | IT | 192.168.10.192/28 | 255.255.255.240 | 192.168.10.193 | 192.168.10.207 |
| 20 | HR | 192.168.10.160/27 | 255.255.255.224 | 192.168.10.161 | 192.168.10.191 |
| 30 | Finance | 192.168.10.128/27 | 255.255.255.224 | 192.168.10.129 | 192.168.10.159 |
| 40 | Sales | 192.168.10.0/26 | 255.255.255.192 | 192.168.10.1 | 192.168.10.63 |
| 50 | Guest | 192.168.10.64/26 | 255.255.255.192 | 192.168.10.65 | 192.168.10.127 |
| 60 | Servers | 192.168.10.208/28 | 255.255.255.240 | 192.168.10.209 | 192.168.10.223 |
| 99 | Management | 192.168.10.224/28 | 255.255.255.240 | 192.168.10.225 | 192.168.10.239 |

## DHCP Allocation

| VLAN | Starting IP | Ending IP | Maximum Leases |
|---|---|---|---|
| 10 | 192.168.10.194 | 192.168.10.206 | 13 |
| 20 | 192.168.10.162 | 192.168.10.190 | 29 |
| 30 | 192.168.10.130 | 192.168.10.158 | 29 |
| 40 | 192.168.10.2 | 192.168.10.62 | 61 |
| 50 | 192.168.10.66 | 192.168.10.126 | 61 |

## Static IP Assignments

| Device | IP Address | VLAN |
|---|---|---|
| DHCP-SRV | 192.168.10.210 | 60 |
| DNS-SRV | 192.168.10.211 | 60 |
| SW1-CORE | 192.168.10.226 | 99 |
| SW2-ACCESS | 192.168.10.227 | 99 |
| SW3-ACCESS | 192.168.10.228 | 99 |

## External Network Assignments

| Device | Interface | IP Address |
|---|---|---|
| R1-EDGE | G0/1 | 203.0.113.1/30 |
| R2-ISP | G0/0 | 203.0.113.2/30 |
| R2-ISP | G0/1 | 198.51.100.1/24 |
| WEB-SRV | Fa0 | 198.51.100.10/24 |

The external network uses documentation-specific IPv4 address ranges to simulate internet connectivity within Cisco Packet Tracer.

## Design Considerations

Subnets were allocated from largest to smallest to ensure that each department had sufficient usable IP addresses without overlapping address ranges. An additional usable address was accounted for in each subnet to accommodate its default gateway.

A dedicated management VLAN was included to separate network device administration from regular employee traffic. Access to this VLAN will be restricted through network security policies.

The remaining address block, 192.168.10.240/28, is reserved for future expansion. While the current addressing scheme satisfies the company's requirements, certain departments, particularly IT, have limited room for additional hosts.

## Implementation Status

Addressing plan completed. Device configuration and connectivity validation are pending.