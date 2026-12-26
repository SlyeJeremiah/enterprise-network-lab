# VLAN Configuration

## Objective

The objective was to create a number of VLANs to support multiple departments. The VLANs provide logical network segmentation to control communication between departments. Secure network device management will also be implemented.

## VLAN Assignments

On each of the switches, appropriate VLANs were created depending on prior implementation planning. SW1-CORE had 7 VLANs created, while SW2-ACCESS and SW3-ACCESS both had 4.

### SW1-CORE

| VLAN | Department |
|---|---|
| 10 | IT |
| 20 | HR |
| 30 | Finance |
| 40 | Sales |
| 50 | Guest |
| 60 | Servers |
| 99 | Management |

### SW2-ACCESS

| VLAN | Department |
|---|---|
| 10 | IT |
| 20 | HR |
| 30 | Finance |
| 99 | Management |

### SW3-ACCESS

| VLAN | Department |
|---|---|
| 40 | Sales |
| 50 | Guest |
| 60 | Servers |
| 99 | Management |

## Switch Port Assignments

The ports that link the switches to their corresponding PCs were assigned by switching the ports themselves to different VLANs that were previously configured.

### SW2-ACCESS

| VLAN | Department | Ports |
|---|---|---|
| 10 | IT | Fa0/1, Fa0/2 |
| 20 | HR | Fa0/3, Fa0/4 |
| 30 | Finance | Fa0/5, Fa0/6 |
| 99 | Management | N/A — Management SVI |

### SW3-ACCESS

| VLAN | Department | Ports |
|---|---|---|
| 40 | Sales | Fa0/1, Fa0/2 |
| 50 | Guest | Fa0/3, Fa0/4 |
| 60 | Servers | Fa0/5, Fa0/6 |
| 99 | Management | N/A — Management SVI |

## Configuration Process

To create a VLAN, on the switch you must `enable` into Privileged EXEC mode. You then `config terminal` to get into Global Configuration mode where you will enter `vlan <arbitrary number>` to create that VLAN and get into VLAN Configuration mode. You can change the name of the VLAN with `name <arbitrary name>`. Exit the VLAN Configuration mode with `exit`, and you can repeat the steps before to create more VLANs.

To assign ports to a particular VLAN, select an interface or interface range with `interface range fa0/1 - 2` for example. For my project, I explicitly configured the endpoint interfaces as access ports using the `switchport mode access` command. From there you can set the VLAN when the interface is in access mode with `switchport access vlan <arbitrary VLAN number>`. You can repeat this process with other interface ranges for your different VLANs. 

## Verification and Testing

| Test | Expected | Actual |
|---|---|---|
| IT-PC1 -> IT-PC2 | Success | Success |
| IT-PC1 -> HR-PC1 | Failure | Failure |
| Same subnet, different VLANs | Failure | Failure |
| VLAN membership verification | Correct assignments | Correct assignments |

## Security Considerations

VLANs provide Layer 2 segmentation, but once inter-VLAN routing is enabled, additional access controls will be necessary to enforce security policies between departments.

## Screenshots

### Before VLAN Configuration

![SW2 Before VLAN Configuration](../screenshots/04-vlans/sw2-before-vlan-configuration.png)

### After VLAN Configuration

![SW2 After VLAN Configuration](../screenshots/04-vlans/sw2-after-vlan-configuration.png)

### Connectivity Testing

![IT-PC1 Connectivity Testing](../screenshots/04-vlans/it-pc1-connectivity-testing.png)

