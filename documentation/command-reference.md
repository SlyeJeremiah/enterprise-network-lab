# Network Administration Command Reference

This document serves as a reference for networking commands learned and used throughout the enterprise network lab. Commands are organized by functionality rather than project phase.

## Table of Contents

- [Cisco IOS Fundamentals](#cisco-ios-fundamentals)
- [Interface Configuration and Verification](#interface-configuration-and-verification)
- [VLANs and Layer 2 Switching](#vlans-and-layer-2-switching)
- [VLAN Trunking](#vlan-trunking)
- [IPv4 and Routing](#ipv4-and-routing)
- [Switch Management](#switch-management)
- [End Device Networking Commands](#end-device-networking-commands)
- [Troubleshooting Methodology](#troubleshooting-methodology)

## Cisco IOS Fundamentals

### CLI Modes

| Mode | Prompt | Purpose |
|---|---|---|
| User EXEC | `Device>` | Basic device monitoring |
| Privileged EXEC | `Device#` | Advanced monitoring and configuration access |
| Global Configuration | `Device(config)#` | Device-wide configuration |
| Interface Configuration | `Device(config-if)#` | Configuration of a specific interface |
| Interface Range Configuration | `Device(config-if-range)#` | Configuration of multiple interfaces |
| VLAN Configuration | `Device(config-vlan)#` | Configuration of a VLAN |
| Subinterface Configuration | `Device(config-subif)#` | Configuration of a logical router interface |

### CLI Navigation

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `disable` | Return to user EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `exit` | Exit the current configuration mode |
| `end` | Return directly to privileged EXEC mode |
| `do show ...` | Execute a show command from configuration mode |

### Command Discovery

| Command or Shortcut | Purpose |
|---|---|
| `?` | Display available commands or arguments |
| `show ?` | Discover available show commands |
| `interface ?` | Discover available interface types |
| `switchport trunk allowed vlan ?` | Discover allowed VLAN configuration options |
| Tab | Autocomplete partially entered commands |
| Up Arrow | Retrieve previously entered commands |
| Ctrl+Z | Return to privileged EXEC mode |
| Space | Display the next page of command output |
| Enter | Display the next line of command output |

Cisco IOS supports unambiguous command abbreviations. For example, `conf t` can be used instead of `configure terminal`, and `show ip int br` can be used instead of `show ip interface brief`.

### Initial Device Configuration

Mode: Global Configuration

| Command | Purpose |
|---|---|
| `hostname SW1-CORE` | Assign a hostname to a device |
| `no ip domain-lookup` | Prevent automatic DNS lookups for unrecognized commands |

### Configuration Management

Mode: Privileged EXEC

| Command | Purpose |
|---|---|
| `show running-config` | Display the currently active configuration |
| `show startup-config` | Display the saved startup configuration |
| `copy running-config startup-config` | Save the active configuration |
| `show running-config \| include description` | Filter configuration output to display interface descriptions |

## Interface Configuration and Verification

### Interface Configuration

| Command | Mode | Purpose |
|---|---|---|
| `interface fa0/1` | Global Configuration | Select a FastEthernet interface |
| `interface gi0/1` | Global Configuration | Select a GigabitEthernet interface |
| `interface range fa0/1 - 2` | Global Configuration | Select multiple interfaces |
| `description TEXT` | Interface Configuration | Assign an interface description |
| `shutdown` | Interface Configuration | Administratively disable an interface |
| `no shutdown` | Interface Configuration | Administratively enable an interface |

### Interface Verification

Mode: Privileged EXEC

| Command | Purpose |
|---|---|
| `show interfaces` | Display detailed interface information and statistics |
| `show interfaces fa0/1` | Display information about a specific interface |
| `show interfaces status` | Display switch port status, VLAN, speed, and duplex |
| `show interfaces fa0/2 status` | Display the status of a specific switch port |
| `show interfaces description` | Display interface descriptions |
| `show ip interface brief` | Display interface IP addresses and operational status |

### Device Discovery

Mode: Privileged EXEC

| Command | Purpose |
|---|---|
| `show cdp neighbors` | Display directly connected Cisco devices and their interfaces |

## VLANs and Layer 2 Switching

### VLAN Configuration

| Command | Mode | Purpose |
|---|---|---|
| `vlan 10` | Global Configuration | Create or select VLAN 10 |
| `name IT` | VLAN Configuration | Assign a name to the selected VLAN |

Example:

```ios
configure terminal
vlan 10
name IT
exit
```

### Access Port Configuration

Mode: Interface or Interface Range Configuration

| Command | Purpose |
|---|---|
| `switchport mode access` | Configure an interface as a static access port |
| `switchport access vlan 10` | Assign an access port to VLAN 10 |

Example:

```ios
configure terminal
interface range fa0/1 - 2
switchport mode access
switchport access vlan 10
exit
```

### VLAN and MAC Address Verification

Mode: Privileged EXEC

| Command | Purpose |
|---|---|
| `show vlan brief` | Display configured VLANs and access port assignments |
| `show interfaces fa0/1 switchport` | Display administrative and operational switchport settings |
| `show mac address-table` | Display learned MAC addresses, VLANs, and interfaces |

The MAC address table is used by switches to determine which interface should be used to forward an Ethernet frame.

## VLAN Trunking

### Trunk Configuration

Mode: Interface Configuration

| Command | Purpose |
|---|---|
| `switchport mode trunk` | Configure an interface as a trunk port |
| `switchport trunk allowed vlan 10,20,30,99` | Set the VLANs permitted to travel across a trunk |
| `switchport trunk allowed vlan add 40` | Add VLAN 40 to the existing allowed VLAN list |
| `switchport trunk allowed vlan remove 40` | Remove VLAN 40 from the existing allowed VLAN list |

Example:

```ios
configure terminal
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,99
exit
```

Entering a VLAN list without the add or remove argument replaces the existing allowed VLAN list.

### Trunk Verification

Mode: Privileged EXEC

| Command | Purpose |
|---|---|
| `show interfaces trunk` | Display operational trunk ports, native VLANs, and allowed VLANs |
| `show interfaces fa0/2 switchport` | Display detailed trunk and switchport configuration |
| `show interfaces fa0/2 status` | Verify the physical and operational status of a trunk interface |

An operational trunk does not guarantee that every VLAN is permitted to travel across it. The allowed VLAN list must also be verified.

## IPv4 and Routing

### IP Address Configuration

Mode: Interface or Subinterface Configuration

| Command | Purpose |
|---|---|
| `ip address 192.168.10.193 255.255.255.240` | Assign an IPv4 address and subnet mask to an interface |

### Router-on-a-Stick Configuration

| Command | Mode | Purpose |
|---|---|---|
| `interface gi0/0.10` | Global Configuration | Create or select a logical router subinterface |
| `encapsulation dot1Q 10` | Subinterface Configuration | Associate the subinterface with VLAN 10 |
| `ip address 192.168.10.193 255.255.255.240` | Subinterface Configuration | Assign the VLAN gateway address |

Example:

```ios
configure terminal
interface gi0/0
no shutdown
exit
interface gi0/0.10
encapsulation dot1Q 10
ip address 192.168.10.193 255.255.255.240
description IT VLAN Gateway
exit
```

### Routing Verification

Mode: Privileged EXEC

| Command | Purpose |
|---|---|
| `show ip route` | Display the IPv4 routing table |
| `show ip interface brief` | Verify interface and subinterface addresses and status |
| `ping 192.168.10.193` | Test IP connectivity to a destination |

### Routing Table Codes

| Code | Meaning |
|---|---|
| C | Directly connected network |
| L | Local interface IP address |
| S | Static route |
| S* | Candidate default static route |
| O | OSPF route |
| R | RIP route |

## Switch Management

### Management SVI Configuration

| Command | Mode | Purpose |
|---|---|---|
| `interface vlan 99` | Global Configuration | Create or select the management SVI |
| `ip address 192.168.10.226 255.255.255.240` | Interface Configuration | Assign a management IP address |
| `ip default-gateway 192.168.10.225` | Global Configuration | Configure the default gateway for Layer 2 switch management traffic |

Example:

```ios
configure terminal
interface vlan 99
description Management Interface
ip address 192.168.10.226 255.255.255.240
no shutdown
exit
ip default-gateway 192.168.10.225
```

An SVI provides an IP interface for the switch. On a Layer 2 switch, configuring a management SVI and default gateway does not enable inter-VLAN routing.

## End Device Networking Commands

The following commands are executed from the command prompt of an end device rather than the Cisco IOS CLI.

| Command | Purpose |
|---|---|
| `ipconfig` | Display basic IP configuration |
| `ipconfig /all` | Display detailed network adapter configuration |
| `ping 192.168.10.193` | Test connectivity to a destination using ICMP |
| `arp -a` | Display cached IPv4-to-MAC address mappings |

### MAC Address Table vs. ARP Table

| Table | Mapping | Purpose |
|---|---|---|
| MAC Address Table | VLAN and MAC address to switch interface | Ethernet frame forwarding |
| ARP Table | IPv4 address to MAC address | Local network address resolution |

## Troubleshooting Methodology

1. Identify the problem and determine which devices or network segments are affected.
2. Gather information before modifying any configurations.
3. Verify physical connectivity and interface status.
4. Verify VLAN membership, switchport modes, and trunk configurations.
5. Verify IP addresses, subnet masks, and default gateways.
6. Examine MAC address tables, ARP tables, and routing tables when necessary.
7. Identify the root cause and implement a solution.
8. Repeat the original tests to verify that connectivity has been restored.
9. Document the issue, investigation, solution, and verification results.

### Common Diagnostic Commands

| Issue | Commands |
|---|---|
| Physical connectivity | `show interfaces status`, `show interfaces` |
| Incorrect VLAN assignment | `show vlan brief`, `show interfaces fa0/1 switchport` |
| MAC address learning | `show mac address-table` |
| Trunk connectivity | `show interfaces trunk`, `show interfaces fa0/2 switchport` |
| Incorrect IP configuration | `ipconfig /all`, `show ip interface brief` |
| Routing issues | `show ip route`, `ping` |
| Address resolution | `arp -a` |

### Troubleshooting Notes

- An interface can be operational while certain traffic is blocked due to a configuration issue.
- VLANs create separate Layer 2 broadcast domains.
- Inter-VLAN communication requires Layer 3 routing.
- VLAN segmentation alone does not enforce access restrictions once inter-VLAN routing is enabled.
- Use context-sensitive help when unsure of command syntax.
- Always verify connectivity after making configuration changes.
- Save configurations after confirming that the network is functioning as intended.