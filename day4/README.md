# Day 4: OPNsense Firewall VM, R1 as the Edge Router, and OSPF

**Date:** 24 Nov 2026

**Goal:** Add a real firewall to the lab the way an enterprise network would have one. Internet traffic now goes MLS → firewall → edge router → internet. R1 does NAT at the edge, OPNsense does the filtering, and OSPF shares routes between all three so I don't need static routes.

> Disclaimer: see the [main README](../README.md).

> **Status:** Phase 3 (firewall) complete.

[Day 3 write-up](../day3/README.md) covers the security VLAN and ACLs this builds on.

## Main idea

Before today, R1 sat between the MLS and my home Deco router and did NAT for the lab. There was no firewall. Now an OPNsense VM runs on my main PC between the MLS and R1. It has two network cards: the motherboard port goes to the MLS (LAN side) and a USB-to-Ethernet adapter goes to R1 (WAN side). The MLS still routes between my VLANs, so only traffic leaving the lab goes through the firewall.

![Day 4 topology](../diagrams/day4-topology.png)

> The port labels in this diagram are Packet Tracer's interfaces, so they don't match the real hardware ports. The real links are in the port map below. Packet Tracer can't show a VM sharing a NIC, so the orange note explains it: the MLS port goes to the main PC's onboard NIC, and VirtualBox bridges it to both the DC and the OPNsense LAN. Packet Tracer file: [`day4-topology.pkt`](../diagrams/day4-topology.pkt).

The path from a client to the internet, from my T480 in VLAN 20:

![tracert from the T480](../images/day4/day4-t480-tracert.png)

Hop 1 is the MLS (`10.0.20.1`), hop 2 is the firewall (`10.0.10.2`), hop 3 is R1 (`10.0.0.1`), and hop 4 is my Deco (`192.168.68.1`).

## Thoughts

Day 4 was the hardest day so far. I wanted the lab to look more like a real business network, so I added a firewall and kept R1 as the edge router. Most of my time went into getting OPNsense set up and working. When everything finally worked, I expected to feel relieved, but I mostly felt empty. I want to be honest that I used AI a lot for this build. Without it, this would have taken me months. I give credit where it's due. I feel like I understand the overall design and how the pieces fit together, and AI helped me with the exact commands and settings. 

## Addressing

| Network | Subnet | Addresses |
|---|---|---|
| Transit, R1 ↔ firewall | `10.0.0.0/30` | R1 Gi0/0/1 `10.0.0.1`, OPNsense WAN `10.0.0.2` |
| VLAN 10 | `10.0.10.0/24` | MLS `10.0.10.1`, OPNsense LAN `10.0.10.2`, DC `10.0.10.10`, DHCP pool `.100–.200` |
| VLAN 20 | `10.0.20.0/24` | MLS `10.0.20.1` (unchanged) |
| VLAN 30 | `10.0.30.0/24` | MLS `10.0.30.1` (unchanged) |
| Home network | `192.168.68.0/22` | R1 Gi0/0/0 by DHCP from the Deco |
| Old router link (retired) | `10.0.99.0/30` | removed |

OSPF router IDs: R1 `1.1.1.1`, OPNsense `2.2.2.2`, MLS `3.3.3.3`. Everything is in area 0.

## Physical port map (changes)

| Link | Port A | Port B | Notes |
|---|---|---|---|
| R1 to firewall WAN | R1 `Gi0/0/1` | Main PC USB adapter (ASIX AX88179) | Was the R1 ↔ MLS link. `Gi0/0/2` on the ISR4331 is SFP only, so I reused `Gi0/0/1`. |
| Firewall LAN to MLS | MLS `Gi1/0/7` | Main PC onboard NIC | Same cable as before. Now shared by the Windows host, the DC VM and the firewall LAN. |
| Old R1 ↔ MLS link | MLS `Gi1/0/5` | — | Shut down, IP removed, described as retired |

## Design decisions

- **OPNsense instead of pfSense.** OPNsense has a normal ISO download.
- **Firewall as a VM on the main PC.** I already run the DC there and didn't want to buy another box. VirtualBox bridges each VM network card to a physical port. The downside is that if the main PC is off, the lab has no internet.
- **R1 stays as the edge router.** This copies a common enterprise layout: edge router → firewall → core switch. R1 does NAT to my Deco, so OPNsense does not NAT.
- **The MLS keeps inter-VLAN routing.** Traffic between VLANs never reaches the firewall. 
- **The firewall LAN sits in VLAN 10.** 
- **VLAN 30 gets no internet.** There is no firewall rule for `10.0.30.0/24`, so the default deny blocks it. 
- **DNS chain.** Clients still use the DC for DNS so domain logins keep working. The DC forwards internet lookups to the firewall's resolver (Unbound), which goes out to `1.1.1.1` and `8.8.8.8`.
- **OSPF instead of static routes.** Each device advertises its own networks and R1 advertises the default route.

## Steps

### 1. OPNsense VM in VirtualBox

- Downloaded the **dvd** image (`OPNsense-26.7-dvd-amd64.iso.bz2`), checked the SHA-256 hash, and extracted it with 7-Zip.
- On Windows, I unchecked IPv4, IPv6 and file sharing on the USB adapter, so only the VM uses it. Only the VirtualBox bridge driver stays checked.
- VM: FreeBSD (64-bit), 2 CPUs, 4 GB RAM, 20 GB disk.
- Adapter 1: bridged to the USB adapter (WAN). Adapter 2: bridged to the onboard NIC (LAN). Both use **Intel PRO/1000 MT Desktop** with promiscuous mode set to Allow All.
- Installed with ZFS (stripe, one disk), set the root password, then **removed the ISO** and set the boot order to hard disk only.

### 2. Console setup

- Option 1: WAN = `em0`, LAN = `em1`.
- Option 2: LAN `10.0.10.2/24` with no DHCP server. WAN `10.0.0.2/30` with gateway `10.0.0.1`.

![Console after setup](../images/day4/day4-opnsense-console-interfaces.png)

Pings from the firewall to the MLS and the DC, and from the DC to the firewall:

![Firewall ping to MLS](../images/day4/day4-fw-ping-mls.png)
![Firewall ping to DC](../images/day4/day4-fw-ping-dc.png)
![DC ping to firewall](../images/day4/day4-dc-ping-firewall.png)

### 3. Web GUI and setup wizard

From the DC I opened `https://10.0.10.2` and ran the wizard:

- Hostname `fw1`, domain `johndom.csnt`, time zone `Pacific/Honolulu`
- DNS servers `1.1.1.1` and `8.8.8.8`, Unbound resolver on
- WAN static `10.0.0.2/30` with gateway `10.0.0.1`. **Unchecked** "Block RFC1918 private networks" and "Block bogon networks", because R1 and the lab use private addresses.
- DHCP server on LAN **off**, because the DC does DHCP

![GUI opened from the DC](../images/day4/day4-opnsense-gui-from-dc.png)

Before adding plugins, I updated OPNsense to 26.7.10.

![Dashboard after the update](../images/day4/day4-opnsense-dashboard-26.7.10.png)

### 4. R1 as the edge router

R1 ([full config](../configs/R1-isr4331-day4.cfg)):

```
interface GigabitEthernet0/0/1
 description Transit to fw1
 ip address 10.0.0.1 255.255.255.252
 ip nat inside
ip access-list standard 1
 30 permit 10.0.0.0 0.0.0.3
```

Entry 30 lets the firewall's own WAN address use NAT, so it can get updates. Gi0/0/0 to the Deco stays the same (`ip nat outside`, DHCP).

![R1 interfaces](../images/day4/day4-r1-ip-int-brief.png)

Tests from the firewall to R1 and to the internet:

![Firewall ping to R1](../images/day4/day4-fw-ping-r1.png)
![Firewall ping to google.com](../images/day4/day4-fw-ping-google.png)

### 5. Cutover with static routes first

I moved the traffic over with static routes first, so I could test the path before adding OSPF.

**OPNsense:**
- Gateway `MLS_GW` = `10.0.10.1` on LAN (not an upstream gateway)
- Routes `10.0.20.0/24` and `10.0.30.0/24` via `MLS_GW`
- Firewall → NAT → Outbound: **disabled** (R1 does NAT)

**MLS:**
```
no ip route 0.0.0.0 0.0.0.0 10.0.99.1
ip route 0.0.0.0 0.0.0.0 10.0.10.2
```

**R1:**
```
ip route 10.0.10.0 255.255.255.0 10.0.0.2
ip route 10.0.20.0 255.255.255.0 10.0.0.2
```

![R1 static routes](../images/day4/day4-r1-static-routes.png)
![MLS default route](../images/day4/day4-mls-default-route-static.png)

### 6. Firewall rules

At first, VLAN 20 traffic hit "Default deny". The default LAN rule only allows the LAN network (`10.0.10.0/24`).

![VLAN 20 blocked](../images/day4/day4-liveview-vlan20-blocked.png)

I added a LAN rule: pass, IPv4, any protocol, source `10.0.20.0/24`, destination any. Then I clicked **Apply changes**. `pfctl -sr` confirms the rule is loaded:

![VLAN 20 rule in pf](../images/day4/day4-pfctl-vlan20-rule.png)
![Traffic passing](../images/day4/day4-liveview-pass.png)

Final rule list: the default LAN rules, VLAN 20 out, and OSPF from R1 on WAN. The second VLAN 20 rule has the gateway set to `WAN_GW` by mistake. I plan to delete it, since the plain rule already does the job.

![Firewall rules](../images/day4/day4-firewall-rules.png)

### 7. DNS

On the DC: DNS Manager → server Properties → Forwarders → `10.0.10.2`.

![DC DNS forwarder](../images/day4/day4-dc-dns-forwarder.png)

### 8. OSPF

**R1:**
```
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.3 area 0
 default-information originate
```

**MLS** ([full config](../configs/MLS-3650-day4.cfg)):
```
router ospf 1
 router-id 3.3.3.3
 passive-interface default
 no passive-interface Vlan10
 network 10.0.10.0 0.0.0.255 area 0
 network 10.0.20.0 0.0.0.255 area 0
 network 10.0.30.0 0.0.0.255 area 0
```
`passive-interface default` advertises all the VLANs but only sends OSPF hellos on VLAN 10, where the firewall is. Clients never see OSPF traffic.

**OPNsense** (os-frr plugin):
- Routing → General: enabled, with **OSPF** selected under "Enabled daemons"
- Routing → OSPF: enabled, router ID `2.2.2.2`, area `0.0.0.0` created on the Areas tab
- Networks `10.0.0.0/30` and `10.0.10.0/24` in area 0. Interfaces WAN and LAN in area 0 with default timers (hello 10, dead 40, same as Cisco)
- Firewall rule on WAN: pass, protocol OSPF, source `10.0.0.1`

![FRR plugin](../images/day4/day4-frr-plugin.png)

All three devices became neighbors:

![R1 OSPF neighbor](../images/day4/day4-r1-ospf-neighbor.png)
![MLS OSPF neighbor](../images/day4/day4-mls-ospf-neighbor.png)
![Firewall OSPF neighbors](../images/day4/day4-fw-ospf-neighbors.png)

OPNsense learned VLAN 20 from the MLS and the default route from R1 (`N E2 0.0.0.0/0`):

![OPNsense OSPF routes](../images/day4/day4-opnsense-ospf-routes.png)

### 9. Removing the static routes

Once OSPF was up, I removed the static routes on R1, the MLS and OPNsense. The routes now show as `O` (OSPF) instead of `S` (static). R1 keeps only its default route to the Deco.

R1 learned VLAN 10 and VLAN 20 from the firewall. Its only static route left is the default route to the Deco (`S*`):

![R1 routes after OSPF](../images/day4/day4-r1-ospf-routes.png)

The MLS learned its default route from R1 through the firewall (`O*E2 0.0.0.0/0 via 10.0.10.2`), plus the transit link:

![MLS routes after OSPF](../images/day4/day4-mls-ospf-routes.png)

### 10. Small hardening

```
interface Vlan10
 no ip redirects
interface GigabitEthernet1/0/5
 description RETIRED old link to R1
 no ip address
 shutdown
```

`no ip redirects` stops the MLS from telling VLAN 10 hosts to skip it and talk to the firewall directly. 

## What I built and verified

- An OPNsense firewall VM with WAN and LAN on two physical NICs, updated to 26.7.10
- R1 as the edge router doing NAT, with a /30 transit link to the firewall
- All internet traffic goes through the firewall, verified with `tracert` (MLS → firewall → R1 → Deco)
- VLAN 10 and VLAN 20 reach the internet. VLAN 30 has no allow rule, so it is blocked by default.
- DNS: clients → DC → OPNsense Unbound → internet
- OSPF area 0 between R1, OPNsense and the MLS, all neighbors FULL, with the default route coming from R1
- Static routes removed, old router link retired, ICMP redirects off on VLAN 10

## Problems and lessons

- **Downloaded the wrong image.** The `vga` image is an `.img` for USB sticks. VirtualBox needs the `dvd` image, which is an `.iso`. OPNsense also isn't a ready-made VM like Kali's VM downloads.
- **"CPU doesn't support long mode."** The VM type was 32-bit FreeBSD. OPNsense is 64-bit only.
- **The adapters showed up as `le0`/`le1`.** That's the old PCnet card. I switched both adapters to Intel PRO/1000 so they became `em0`/`em1`.
- **The WAN got a `192.168.68.x` address from the Deco.** One adapter was bridged to the PC's Wi-Fi card instead of the USB adapter.
- **WAN and LAN got swapped.** In console option 1, the **first** prompt is WAN, not "interface 1". Typing `em1` there put the WAN on my LAN port, and the firewall then asked my DC for a DHCP address (`.103`).
- **My settings reset after every reboot.** This was the biggest one. `df -h /` showed `/dev/iso9660/OPNSENSE_INSTALL`, so the VM was running the installer from RAM the whole time. Removing the ISO and setting the boot order to hard disk fixed it.
- **Chrome timed out on the GUI.** The GUI was on HTTP at one point. The address must match (`http://` vs `https://`).
- **`Gi0/0/2` on the ISR4331 is an SFP slot,** not RJ45. I reused `Gi0/0/1`.
- **A rule I added did nothing.** OPNsense saves the rule but doesn't use it until you click **Apply changes**. `pfctl -sr` and the Live View showed it wasn't loaded.
- **No OSPF neighbors at first.** `vtysh -c "show ip ospf"` said `ospfd is not running`, because OSPF wasn't selected under "Enabled daemons". The Live View also showed the WAN blocking R1's hellos, so I added an OSPF rule on WAN.
- **OPNsense needs the OSPF area created first,** on the Areas tab. Cisco creates it automatically.
- **VLAN 30 isn't in the OSPF table yet.** The cameras weren't plugged in, so the VLAN 30 interface on the MLS was down and there was nothing to advertise.
- **tcpdump helped a lot.** Watching ARP, ICMP and OSPF packets on `em0` and `em1` showed exactly where things broke.


## Files for Day 4

```
day4/README.md                 this file
configs/R1-isr4331-day4.cfg    R1 running config (certificate blobs removed)
configs/MLS-3650-day4.cfg      sanitized MLS running config (password hashes removed)
diagrams/day4-topology.png     topology diagram
diagrams/day4-topology.pkt     Packet Tracer file
images/day4/day4-*             screenshots used above
```

