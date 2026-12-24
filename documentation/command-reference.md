# Network Administration Command Reference

## Cisco IOS

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `?` | Display context-sensitive help |
| `show ?` | Discover available show commands |
| `show interfaces status` | View switch port status, VLAN, speed, and duplex |
| `show ip interface brief` | View interface IP addresses and operational status |
| `show vlan brief` | View configured VLANs and access port assignments |
| `show interfaces fa0/1` | View detailed information about a specific interface |
| `configure terminal` | Enter global configuration mode |
| `hostname NAME`| Change device hostname |
| `no ip domain-lookup` | Disable automatic DNS lookups |
| `interface fa0/1` | Enter interface configuration mode |
| `description TEXT` | Add an interface description |
| `exit` | Return to previous mode |
| `end` | Return to privileged EXEC mode |
| `show running-config` | View active configuration |
| `show startup-config`	| View saved configuration |
| `show interfaces description`	| View interface descriptions |
| `copy running-config startup-config` | Save active configuration |
| `do show ...`	| Run diagnostic commands from configuration mode |
| `vlan 10` | Create or select VLAN 10 |
| `name IT` | Name the selected VLAN |
| `interface range fa0/1 - 2` | Configure multiple interfaces |
| `switchport mode access` | Set static access mode |
| `switchport access vlan 10` |	Assign an access VLAN |
| `show vlan brief` | Verify VLAN membership |
| `show interfaces fa0/1 switchport` | Inspect switchport configuration |
| `show mac address-table` | Inspect learned MAC addresses |
| `arp -a` | Display host ARP cache |
| `show running-config \| include description` | Filter configuration output |
| `show interfaces status` | Verify physical connections |
| `show interfaces trunk` | Display operational trunk ports |
| `show interfaces ... switchport` | Examine administrative and operational switchport modes |
| `show cdp neighbors` | Discover directly connected Cisco devices |
| `interface gi0/0.10` | Creates or selects a logical subinterface (in this case subinterface gig 0/0.10) |
| `encapsulation dot1Q 10` | Associates the subinterface with VLAN 10 |
| `ip address`| Assigns the default gateway address |
| `ip default-gateway ...` | Allows the Layer 2 switch's management traffic to reach devices outside its local subnet |

## Command Discovery

- Use `?` to discover available commands and arguments.
- Use Tab to autocomplete partially entered commands.
- Use the Up Arrow to retrieve previously entered commands.
- Use unambiguous abbreviations, such as `show int brief` where supported by the device.

## Troubleshooting Principles

- Gather information before modifying configurations.
- Verify physical connectivity before investigating IP addressing.
- Identify the affected OSI layer.
- Verify the results after implementing a solution.