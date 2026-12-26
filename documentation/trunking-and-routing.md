# Trunking and Inter-VLAN Routing

## Objective

The objective of this phase was to establish communication between VLANs by configuring trunk links between network devices and implementing inter-VLAN routing using a router-on-a-stick configuration. This phase also involved configuring management interfaces on each switch and testing connectivity between different departments.

## Trunk Configuration

I configured trunk ports on the core and access switches to allow traffic from multiple VLANs to travel across a single physical connection. Instead of allowing every VLAN to travel across each trunk, I specified which VLANs were necessary for each connection.

| Switch | Interface | Connected Device | Allowed VLANs |
|---|---|---|---|
| SW1-CORE | Fa0/1 | SW2-ACCESS | 10,20,30,99 |
| SW1-CORE | Fa0/2 | SW3-ACCESS | 40,50,60,99 |
| SW1-CORE | Gi0/1 | R1-EDGE | 10,20,30,40,50,60,99 |
| SW2-ACCESS | Gi0/1 | SW1-CORE | 10,20,30,99 |
| SW3-ACCESS | Gi0/1 | SW1-CORE | 40,50,60,99 |

The following commands are an example of how I configured a trunk interface on SW1-CORE.

```bash
enable
configure terminal
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,99
exit
```

IEEE 802.1Q tagging allows the receiving network device to identify which VLAN a frame belongs to. The native VLAN was left as VLAN 1 for this phase.

The following commands were used to investigate and verify trunk configurations.

```bash
show interfaces trunk
show interfaces status
show interfaces fa0/1 switchport
show vlan brief
```

**SW1-CORE**

![SW1-CORE trunk configuration](../screenshots/05-routing/sw1-core-trunk-status.png)

**SW2-ACCESS**

![SW2-ACCESS trunk configuration](../screenshots/05-routing/sw2-access-trunk-status.png)

**SW3-ACCESS**

![SW3-ACCESS trunk configuration](../screenshots/05-routing/sw3-access-trunk-status.png)

## Router-on-a-Stick Configuration

Since the switches operate at Layer 2, I configured subinterfaces on R1-EDGE to allow communication between different VLANs. Each subinterface was assigned an IP address based on the VLSM addressing plan and serves as the default gateway for its respective VLAN.

| Subinterface | VLAN | Default Gateway | Subnet Mask |
|---|---|---|---|
| Gi0/0.10 | 10 | 192.168.10.193 | 255.255.255.240 |
| Gi0/0.20 | 20 | 192.168.10.161 | 255.255.255.224 |
| Gi0/0.30 | 30 | 192.168.10.129 | 255.255.255.224 |
| Gi0/0.40 | 40 | 192.168.10.1 | 255.255.255.192 |
| Gi0/0.50 | 50 | 192.168.10.65 | 255.255.255.192 |
| Gi0/0.60 | 60 | 192.168.10.209 | 255.255.255.240 |
| Gi0/0.99 | 99 | 192.168.10.225 | 255.255.255.240 |

The following commands demonstrate how I configured the subinterface for the IT department.

```bash
configure terminal
interface gigabitEthernet 0/0
no shutdown
exit
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.193 255.255.255.240
description IT VLAN Gateway
exit
```

The same process was used to configure the remaining subinterfaces using their respective VLAN IDs, IP addresses, and subnet masks.

Since each VLAN network is directly connected to R1-EDGE through a subinterface, static routes and dynamic routing protocols are not necessary for communication between these networks.

Verification commands:

```bash
show ip interface brief
show ip route
show running-config
```

**Router Subinterfaces**

![R1-EDGE subinterfaces](../screenshots/05-routing/r1-edge-subinterfaces.png)

**Routing Table**

![R1-EDGE routing table](../screenshots/05-routing/r1-edge-routing-table.png)

## Switch Management Interfaces

VLAN 99 was designated as the management VLAN. A Switch Virtual Interface (SVI) was configured on each switch to provide an IP address that can be used for network management.

| Switch | Management IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| SW1-CORE | 192.168.10.226 | 255.255.255.240 | 192.168.10.225 |
| SW2-ACCESS | 192.168.10.227 | 255.255.255.240 | 192.168.10.225 |
| SW3-ACCESS | 192.168.10.228 | 255.255.255.240 | 192.168.10.225 |

The following is an example of the management interface configuration for SW1-CORE.

```bash
configure terminal
interface vlan 99
description Management Interface
ip address 192.168.10.226 255.255.255.240
no shutdown
exit
ip default-gateway 192.168.10.225
```

The default gateway allows management traffic originating from the switches to reach devices outside the management subnet.

### Management Connectivity Verification

I tested connectivity from SW2-ACCESS to the management
interfaces of the other switches and the default gateway.

![Management VLAN connectivity](../screenshots/05-routing/management-connectivity.png)

## Connectivity Testing

Static IP addresses and default gateways were assigned to selected end devices to test network connectivity before implementing DHCP.

| Source | Destination | Purpose | Expected Result | Actual Result |
|---|---|---|---|---|
| IT-PC1 | IT-PC2 | Same-VLAN connectivity | Success | Succes |
| IT-PC1 | IT Gateway | Default gateway connectivity | Success | Success |
| IT-PC1 | HR-PC1 | Inter-VLAN connectivity | Success | Success |
| IT-PC1 | SALES-PC1 | Inter-VLAN connectivity across switches | Success | Success |
| IT-PC1 | DHCP-SRV | Server connectivity | Success | Success |
| IT-PC1 | SW3-ACCESS | Management connectivity | Success | Success |
| GUEST-PC1 | FIN-PC1 | Guest-to-Finance connectivity | Success | Success |
| SW2-ACCESS | SW3-ACCESS | Management VLAN connectivity | Success | Success |

### Connectivity Verification

**Local and Inter-VLAN Connectivity**

![Local and inter-VLAN connectivity](../screenshots/05-routing/inter-vlan-connectivity-01.png)

**Cross-Switch Connectivity**

![Cross-switch connectivity](../screenshots/05-routing/inter-vlan-connectivity-02.png)

**Guest-to-Finance Connectivity**

![Guest-to-Finance connectivity before ACLs](../screenshots/05-routing/guest-to-finance-connectivity.png)

## Packet Analysis

When a device communicates with another device outside of its subnet, it forwards the packet to its default gateway. The switches use VLAN tagging to identify the VLAN that the traffic belongs to as it travels across trunk links.

Once the packet reaches R1-EDGE, the router examines the destination IP address and determines which subinterface to forward the packet through. The router creates a new Ethernet frame with the appropriate source and destination MAC addresses while the original source and destination IP addresses remain unchanged. The TTL is also decremented as the packet passes through the router.

To observe how traffic travels between VLANs, I used Simulation Mode in Cisco Packet Tracer and sent an ICMP packet from IT-PC1 to SALES-PC1. I followed the packet through the access switch, core switch, and R1-EDGE before it was forwarded toward the Sales department.

By examining the PDU details at R1-EDGE, I was able to observe how the router processes traffic between different networks.

![Inter-VLAN packet analysis](../screenshots/05-routing/packet-analysis.png)

## Troubleshooting

### Scenario: Sales Department Loses Network Connectivity

To practice troubleshooting a network configuration issue, I intentionally removed VLAN 40 from the allowed VLAN list on interface Fa0/2 of SW1-CORE.

I used the Cisco IOS help command (?) to determine how to remove a specific VLAN from a trunk without replacing the entire allowed VLAN list.

```bash
configure terminal
interface fa0/2
switchport trunk allowed vlan remove 40
end
```

### Symptoms

After removing VLAN 40, devices in the Sales department lost connectivity to their default gateway and could no longer communicate with devices in other VLANs. However, connectivity involving other VLANs on the same trunk remained functional.

| Source | Destination | During Outage | After Restoration |
|---|---|---|---|
| SALES-PC1 | 192.168.10.1 | Failure | Success |
| GUEST-PC1 | 192.168.10.65 | Success | Success |
| IT-PC1 | 192.168.10.2 | Failure | Success |
| IT-PC1 | 192.168.10.210 | Success | Success |

### Investigation and Root Cause

I used the following commands to investigate the issue.

```bash
show interfaces fa0/2 status
show interfaces fa0/2 switchport
```

The interface status showed that Fa0/2 was still connected and operating as a trunk. This indicated that the issue was not caused by a physical connection failure.

The switchport information showed that only VLANs 50, 60, and 99 were enabled on the trunk. VLAN 40 was missing from the allowed VLAN list, which prevented Sales traffic from traveling between SW1-CORE and SW3-ACCESS.

![VLAN 40 removed from the trunk](../screenshots/05-routing/troubleshooting-vlan40-removed.png)

### Solution

To resolve the issue, I added VLAN 40 back to the allowed VLAN list without affecting the other VLANs.

```bash
configure terminal
interface fa0/2
switchport trunk allowed vlan add 40
end
```

I then used the following command to confirm that VLAN 40 was included in the list of enabled trunking VLANs.

```bash
show interfaces fa0/2 switchport
```

The output showed that VLANs 40, 50, 60, and 99 were enabled on the trunk.

![VLAN 40 restored to the trunk](../screenshots/05-routing/troubleshooting-vlan40-restored.png)

After restoring VLAN 40 to the trunk, I repeated the original connectivity tests. All four tests were successful, confirming that connectivity was restored to the Sales department without affecting the other VLANs.

### Lessons Learned

This troubleshooting exercise demonstrated that an interface can remain operational while certain network traffic is unable to pass through it due to a configuration issue. Checking the physical status of an interface alone is not enough to determine whether a network connection is functioning as intended.

I also learned how to use Cisco IOS command discovery to investigate and modify trunk configurations without having to memorize every command.

## Security Considerations

Although VLANs separate devices into different broadcast domains, inter-VLAN routing allows devices in different VLANs to communicate with each other. At this stage, traffic between departments is not restricted.

This presents a security concern because devices in the Guest VLAN can potentially access resources belonging to departments such as Finance and HR. Access Control Lists will be implemented in a later phase to restrict unauthorized communication between VLANs.

Restricting the allowed VLANs on trunk links also helps limit unnecessary VLAN traffic across the network.