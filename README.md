# Inter-VLAN Routing (Router-on-a-Stick) in Cisco Packet Tracer

A small office network simulated in Cisco Packet Tracer. Three departments (Sales, HR, Engineering) are placed in separate VLANs on one switch, and a single router connected over an 802.1Q trunk routes traffic between them.

## Topology

![Topology](screenshots/topology.png)

| Device | Model | Hostname | Role |
|---|---|---|---|
| Router | Cisco 2911 | R1 | Inter-VLAN routing (sub-interfaces on Gig0/0) |
| Switch | Cisco 2960-24TT | SW1 | VLANs, access ports, trunk to router |
| PC-Sales | PC-PT | - | VLAN 10 host |
| PC-HR | PC-PT | - | VLAN 20 host |
| PC-Eng | PC-PT | - | VLAN 30 host |

## Addressing plan

| VLAN | Name | Subnet | Gateway (R1 sub-interface) | Host | Switch port |
|---|---|---|---|---|---|
| 10 | Sales | 192.168.10.0/24 | 192.168.10.1 (Gig0/0.10) | PC-Sales 192.168.10.10 | Fa0/1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 (Gig0/0.20) | PC-HR 192.168.20.10 | Fa0/2 |
| 30 | Engineering | 192.168.30.0/24 | 192.168.30.1 (Gig0/0.30) | PC-Eng 192.168.30.10 | Fa0/3 |

Router Gig0/0 connects to switch Fa0/24, which is configured as a trunk.

## Configuration

### Switch (SW1)

```
enable
configure terminal
hostname SW1
vlan 10
name Sales
vlan 20
name HR
vlan 30
name Engineering
exit
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit
interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
exit
interface fastEthernet 0/3
switchport mode access
switchport access vlan 30
exit
interface fastEthernet 0/24
switchport mode trunk
end
write memory
```

### Router (R1)

```
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
no shutdown
exit
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
end
write memory
```

### End devices

Each PC uses a static IP, a 255.255.255.0 mask, and the gateway from the addressing plan above.

## Verification

Commands used to check the setup:

| Device | Command | What it checks |
|---|---|---|
| SW1 | `show vlan brief` | VLANs 10/20/30 exist and ports are assigned correctly |
| SW1 | `show interfaces trunk` | Fa0/24 is trunking and carries VLANs 10, 20, 30 |
| R1 | `show ip interface brief` | Sub-interfaces are up with the correct IPs |
| PC-Sales | `ping 192.168.20.10` | Sales can reach HR through R1 |
| PC-Sales | `ping 192.168.30.10` | Sales can reach Engineering through R1 |

Screenshots of the results are in the `screenshots/` folder.

> Note: the first ping in Packet Tracer can time out while ARP resolves. Repeating the ping gives the real result.

## What this project demonstrates

- Creating and naming VLANs and assigning access ports
- Configuring an 802.1Q trunk between a switch and a router
- Configuring router sub-interfaces for inter-VLAN routing (router-on-a-stick)
- Static IP addressing and subnetting with /24 networks
- Basic verification and troubleshooting with `show` commands and `ping`

## Repository contents

```
.
├── README.md
├── VLAN_InterVLAN_Lab.pkt      # Packet Tracer file
└── screenshots/
    ├── topology.png
    ├── show-vlan-brief.png
    ├── show-interfaces-trunk.png
    ├── show-ip-interface-brief.png
    └── ping-test.png
```

## Tools

Cisco Packet Tracer

## Author

Sahil Bhandari
