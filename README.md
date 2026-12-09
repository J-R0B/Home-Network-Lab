# Home Network Lab

Disclaimer: I used AI while building this project and writing it up. I don’t claim to know every command or setting, and I’m still learning and developing my skills. As you read, please keep in mind that there may be mistakes, and that my setup may not match how professionals would do it. I built this lab mainly for fun and to learn, with the hope of one day landing a networking job. If you spot something I got wrong or could do better, I’d genuinely welcome the feedback.

Introduction:
My name is John Mindo, and this is a home lab I built mostly for fun. It started with a few switches and has grown into a bigger project as I've picked up more equipment along the way. My main goal is to keep the setup as close as I can to how enterprise networks are actually built and run.

I don't have a set plan. I build whatever interests me next and keep expanding from there. I'm still fairly new to networking, and it caught my interest through the CCNA courses I took in school. I recently earned my CCNA certification, and I want to keep growing in this field. We'll see where this build goes.

## The Lab

![The physical lab](images/day5/day5-lab-overview.jpg)


## Equipment

### Network Gear

| Device | Model | Role in the Lab |
|---|---|---|
| R1 | Cisco ISR 4331 | Edge router, OSPF, CME call server for the IP phones |
| MLS | Cisco Catalyst 3650-24PS | Core switch, inter-VLAN routing, wireless controller for the AP |
| S1 | Cisco Catalyst 2960-X (48-port) | Access switch (VLAN 10, voice VLAN 40, PoE) |
| S2 | Cisco Catalyst 2960-C | Access switch (VLAN 20, voice VLAN 40, PoE) |

### Wireless

| Device | Model | Role in the Lab |
|---|---|---|
| AP1 | Cisco Aironet 2702i | Access point for `LAB-WIFI` (VLAN 60), managed by the MLS, PoE from the MLS |

### Voice

| Device | Model | Role in the Lab |
|---|---|---|
| IP Phone 1 | Cisco 7945G | Extension 1001, on S1 |
| IP Phone 2 | Cisco 7945G | Extension 1002, on S2 |

### Computers

| Device | Role in the Lab |
|---|---|
| Main PC | VirtualBox host for the Windows Server DC and OPNsense firewall VMs |
| Dell OptiPlex 3020 | Domain-joined client (VLAN 10) |
| Lenovo ThinkPad T480 | Domain-joined client (VLAN 20) |

### Virtual Machines

| VM | Host | Role in the Lab |
|---|---|---|
| Windows Server | Main PC | AD DS, DNS, DHCP |
| OPNsense | Main PC | Firewall, OSPF |

### Other

| Device | Role in the Lab |
|---|---|
| Swann NVR + camera | Live monitoring on isolated VLAN 30 |
| Spare 2960-X | Not in use yet |
| USB-to-Ethernet adapter | Second NIC on the main PC for the firewall VM |
| Console cables, homemade Ethernet cables | Cabling and management |

## Build log

| Day | What I built | Write-up |
|---|---|---|
| Day 1 (2 Nov 2026) | Flat network: router NAT, Windows Server with AD, DNS and DHCP, domain-joined clients | [Day 1](day1/README.md) · [build log](docs/day1-build-log.md) |
| Day 2 (3 Nov 2026) | VLANs, trunks, inter-VLAN routing on the multilayer switch, DHCP relay, restricted file share | [Day 2](day2/README.md) |
| Day 3 (10 Nov 2026) | Security VLAN 30 for a Swann NVR and camera, DHCP from the DC, ACLs in both directions, SSH-only management and unused ports shut down | [Day 3](day3/README.md) |
| Day 4 (24 Nov 2026) | OPNsense firewall VM between the MLS and R1, R1 as the edge router with NAT, firewall rules (VLAN 30 blocked from the internet), DNS through the firewall, OSPF area 0 replacing static routes | [Day 4](day4/README.md) |
| Day 5 (3 Dec 2026) | IP phones with CME on R1, voice VLAN 40 on the access switches with PCs behind the phones, DHCP option 150, OPNsense rules for TFTP and SCCP. | [Day 5](day5/README.md) |
| Day 6 (8 Dec 2026) | Wireless: Aironet 2702i AP joined to the 3650 MLS as the controller, AP management VLAN 50, Wi-Fi VLAN 60 isolated with an ACL (internet only), NAT and OPNsense rule for VLAN 60 | [Day 6](day6/README.md) |

## Current topology

![Current topology](diagrams/day6-topology.png)

Network: VLAN 10 `10.0.10.0/24` · VLAN 20 `10.0.20.0/24` · VLAN 30 `10.0.30.0/24` · VLAN 40 (voice) `10.0.40.0/24` · VLAN 50 (AP management) `10.0.50.0/24` · VLAN 60 (Wi-Fi) `10.0.60.0/24` · router ↔ firewall link `10.0.0.0/30` · domain `johndom.csnt`

## Ideas for What's Next

Things I'm thinking about adding. This list changes as I go:

- [ ] Hardening (SSH only, enable secret, port security, DHCP snooping)
- [ ] Group Policy and file shares
- [ ] Monitoring and logging (syslog, SNMP)

## Repo layout

```
day1/       Day 1 write-up (flat network)
day2/       Day 2 write-up (VLANs, inter-VLAN routing, restricted share)
day3/       Day 3 write-up (security VLAN, ACLs, switch hardening)
day4/       Day 4 write-up (OPNsense firewall, edge router, OSPF)
day5/       Day 5 write-up (IP phones, CME, voice VLAN)
day6/       Day 6 write-up (wireless AP, MLS as controller, Wi-Fi VLAN)
configs/    device configs, one set per day
diagrams/   topology diagrams (image + Packet Tracer file), one per day
docs/       build logs
images/     photos and screenshots used in the write-ups
```
