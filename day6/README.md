# Day 6: Wireless with the 3650 as the Controller

**Date:** 8 Dec 2026

**Goal:** Join the Cisco Aironet 2702i access point to the 3650 MLS (acting as the wireless controller), broadcast a lab Wi-Fi network on its own VLAN, and keep Wi-Fi clients away from the rest of the lab with internet access only.

> Disclaimer: see the [main README](../README.md).

[Day 5 write-up](../day5/README.md) covers the IP phones and voice VLAN this builds on.

## Main idea

The AP plugs into MLS `Gi1/0/9`, gets PoE, and sits in VLAN 50. The MLS's wireless management interface is also in VLAN 50, so the AP finds the controller and joins it over CAPWAP. The AP runs in Local mode, so Wi-Fi traffic is tunneled back to the MLS, which drops it into VLAN 60 (Wi-Fi clients, `10.0.60.0/24`). An ACL on VLAN 60 blocks the rest of the lab, and internet traffic goes MLS → OPNsense → R1.

![Day 6 topology](../diagrams/day6-topology.png)

> Packet Tracer file: [`day6-topology.pkt`](../diagrams/day6-topology.pkt).

![AP joined and running](../images/day6/day6-ap-joined.jpg)

## Thoughts

This was my first time configuring an AP, so everything was new to me. Thankfully, my 3650 MLS was able to act as the wireless controller, so I didn't have to buy a separate WLC. Most of my problems came from the AP's Cisco certificates. From my understanding there are multiple certificates that verify different things. Certificates have expiration dates, and on a used AP from 2016 they had already expired so the MLS refused it. The trick was finding a date to set the MLS clock to where both certificates were still valid. 

Adding wireless followed the same pattern as everything else I've added to the network: make the VLANs, add an ACL so Wi-Fi can only reach the DC for DNS and the internet, and add the firewall rules. The new part was the AP itself: it joins the MLS, downloads matching software, and then the MLS pushes the Wi-Fi settings and admin login to it. After that I checked the interfaces and tested it by connecting my phone.

## Setup commands

### MLS: controller, VLANs and AP port

([full config](../configs/MLS-3650-day6.cfg))

```
license right-to-use activate apcount evaluation acceptEULA
wireless mobility controller
clock set hh:mm:ss 1 Nov 2022
vlan 50
vlan 60
interface Vlan50
 ip address 10.0.50.1 255.255.255.0
 ip helper-address 10.0.10.10
interface Vlan60
 ip address 10.0.60.1 255.255.255.0
 ip helper-address 10.0.10.10
router ospf 1
 network 10.0.50.0 0.0.0.255 area 0
 network 10.0.60.0 0.0.0.255 area 0
wireless management interface Vlan50
interface GigabitEthernet1/0/9
 description AP-2702
 switchport access vlan 50
 switchport mode access
```

- The `apcount` evaluation license gives 25 APs for 90 days (ends around 3 March 2027).
- The clock is set back on purpose.

### MLS: WLAN

```
wlan LAB-WIFI 1 LAB-WIFI
 client vlan 60
 no security wpa akm dot1x
 security wpa akm psk set-key ascii 0 <removed>
 no shutdown
ap dot11 5ghz shutdown
ap dot11 5ghz rrm channel dca chan-width 40
no ap dot11 5ghz shutdown
```

- `no security wpa akm dot1x` + `psk` changes the WLAN from enterprise (RADIUS) to a normal Wi-Fi password.
- The 5 GHz radio has to be shut down before its channel width can be changed.

### MLS: VLAN 60 isolation ACL

```
ip access-list extended VLAN60-IN
 permit udp any eq bootpc any eq bootps
 permit udp 10.0.60.0 0.0.0.255 host 10.0.10.10 eq domain
 permit tcp 10.0.60.0 0.0.0.255 host 10.0.10.10 eq domain
 deny   ip 10.0.60.0 0.0.0.255 10.0.0.0 0.255.255.255
 deny   ip 10.0.60.0 0.0.0.255 172.16.0.0 0.15.255.255
 deny   ip 10.0.60.0 0.0.0.255 192.168.0.0 0.0.255.255
 permit ip any any
interface Vlan60
 ip access-group VLAN60-IN in
```

- Line 1 lets clients ask for an address (DHCP).
- Lines 2–3 let clients use the DC for DNS, and nothing else on it.
- Lines 4–6 block every private range, so Wi-Fi can't reach any lab VLAN, the firewall link or my home network.
- The last line lets everything else (the internet) through.

### R1: NAT for VLAN 60

([full config](../configs/R1-isr4331-day6.cfg))

```
ip access-list standard 1
 40 permit 10.0.60.0 0.0.0.255
```

### AP

([full config](../configs/AP-2702i-day6.cfg))

On the AP console I renamed it `AP1`. Everything else on the AP is pushed from the controller.

## Check commands

**MLS clock** is inside the window where both of the AP's certificates are still valid:

![show clock](../images/day6/day6-mls-clock.png)

**AP radio up and one Wi-Fi client** (`show ap dot11 24ghz summary`, `show wireless client summary`):

![show ap summary and wireless client](../images/day6/day6-mls-ap-and-client.png)

Other commands I used:

```
show ap summary
show ap dot11 5ghz summary
show wireless mobility summary
show access-lists VLAN60-IN
show interfaces dot11Radio 0        (on the AP, 2.4 GHz)
show interfaces dot11Radio 1        (on the AP, 5 GHz)
```

## Pings

From the MLS, using the VLAN 60 address as the source:

```
MLS#ping 10.0.10.10 source vlan 60
Packet sent with a source address of 10.0.60.1
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/10 ms

MLS#ping 8.8.8.8 source vlan 60
Packet sent with a source address of 10.0.60.1
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 50/52/60 ms
```

The ping to `8.8.8.8` failed until VLAN 60 was added to R1's NAT list and OPNsense (see problems below).

## iPhone connection

My iPhone joined `LAB-WIFI` on 5 GHz (802.11ac) and got `10.0.60.10` with `10.0.60.1` as its gateway.

![Phone joined LAB-WIFI](../images/day6/day6-phone-joined-labwifi.jpg)
![Phone's VLAN 60 address](../images/day6/day6-phone-labwifi-ip.jpg)

## DHCP settings

The DC has scopes for VLAN 50 (AP) and VLAN 60 (Wi-Fi clients). The iPhone's lease in the VLAN 60 scope:

![DC lease for the iPhone](../images/day6/day6-dc-vlan60-lease.png)

## Firewall

New LAN rule on OPNsense, like the VLAN 20 one: source `10.0.60.0/24`, any destination, "Allow VLAN 60".

![OPNsense VLAN 60 rule](../images/day6/day6-opnsense-vlan60-rule.png)

Live View shows traffic from `10.0.60.10` passing out the WAN:

![Live View passing VLAN 60](../images/day6/day6-liveview-vlan60-pass.png)

## Problems and lessons

- **No console cable the first time.** I first tried to add the AP on Day 5. It got an address but failed to join, then sat on "Downloading" for over an hour. My only console cable was USB to USB-mini, which works on the MLS but not the AP's RJ-45 console port, so I couldn't see what the AP was doing and put wireless on hold. With a USB-C to RJ-45 cable this time, I could watch the AP boot and see the errors right away.

  ![USB-C to RJ-45 console cable](../images/day6/day6-console-cable.jpg)

- **Expired certificates on a used AP.** The AP has two certificates that had expired: its factory certificate (Feb 2026) and the one used to check its software image (Dec 2022). The 3650 has no setting to ignore expired AP certificates. Setting the MLS clock back to 1 Nov 2022, before both dates, let the AP join and download its new software (`15.3(3)JNB6`). **The MLS clock has to stay between Dec 2022 and Feb 2026 or the AP won't rejoin.** This is also why the MLS logs and config show 2022 dates.
- **The AP was left in H-REAP mode.** The previous owner had it in H-REAP (FlexConnect) mode. I changed it to Local, and it then showed Registered.
- **Old saved AP config.** The radios didn't come up until I cleared the previous owner's saved config. The boot log now shows `Config load from flash failed. Initialising Cfg`, which means it started clean.
- **No internet from VLAN 60 at first.** R1's NAT list (ACL 1) didn't include `10.0.60.0/24`, and OPNsense had no rule for it. My checklist for a new VLAN is now: VLAN, SVI, OSPF, DHCP scope, NAT on R1, firewall rule.
- **Check the ACL after typing it.** I typed `dent` instead of `deny` on one line and had to enter it again. `show access-lists` confirms what actually got saved.


## Files for Day 6

```
day6/README.md                 this file
configs/MLS-3650-day6.cfg      MLS running config (password hashes and Wi-Fi key removed)
configs/R1-isr4331-day6.cfg    R1 running config (certificate blobs removed)
configs/AP-2702i-day6.cfg      AP running config (password hashes and certificate blobs removed)
diagrams/day6-topology.png     topology diagram
diagrams/day6-topology.pkt     Packet Tracer file
images/day6/day6-*             screenshots and photos used above
```
