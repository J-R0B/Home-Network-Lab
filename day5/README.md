# Day 5: IP Phones with CME and a Voice VLAN, and a Wireless Controller Attempt

**Date:** 3 Dec 2026

**Goal:** Add the two Cisco 7945 IP phones to the network. Phones on the access switches with a voice VLAN, the PC plugged in behind each phone, and R1 running Cisco Unified Communications Manager Express (CME) as the call server. I also started turning the MLS into a wireless controller for my Aironet 2702i AP, but put that on hold (details below).

> Disclaimer: see the [main README](../README.md).

[Day 4 write-up](../day4/README.md) covers the firewall, edge router and OSPF this builds on.

## Main idea

Each phone plugs into an access switch port, and the PC plugs into the phone's PC port. That one switch port carries two VLANs: the PC's data VLAN and voice VLAN 40. The switch tells the phone to use VLAN 40 through CDP. Phones get their address from the DC, and DHCP option 150 tells them where the call server is. The call server is CME on R1 at `10.0.0.1`, so phone traffic goes MLS → OPNsense → R1, and I needed firewall rules for it.

![Day 5 topology](../diagrams/day5-topology.png)

> The port labels in this diagram are Packet Tracer's interfaces, so they don't match the real hardware ports. The real links are in the port map below. Packet Tracer file: [`day5-topology.pkt`](../diagrams/day5-topology.pkt).

![The whole lab](../images/day5/day5-lab-overview.jpg)

The whole lab as of Day 5, minus the main PC (it sits to the right and runs the DC and OPNsense VMs).

![Call from 1001 to 1002](../images/day5/day5-phones-call-final.jpg)

## Thoughts

Day 5 started as the wireless day and ended up as the voice day. The AP joined the MLS, but its built-in certificate had expired, and after I worked around that it kept getting stuck downloading software. I need a proper RJ-45 console cable to see what the AP is doing, so I paused wireless and moved on to the phones. The phones took a lot of troubleshooting too: TFTP through the firewall, and then R1 not listening for the phones at all. 

## Addressing

| Network | Subnet | Gateway | Who is on it |
|---|---|---|---|
| VLAN 40 (voice) | `10.0.40.0/24` | `10.0.40.1` (MLS SVI) | IP phones, DHCP pool `.10–.50` |
| VLAN 50 (AP management) | `10.0.50.0/24` | `10.0.50.1` (MLS SVI, wireless management interface) | AP (`10.0.50.10`) |
| VLAN 60 (Wi-Fi clients) | `10.0.60.0/24` | `10.0.60.1` (MLS SVI) | Not in use yet |
| CME | — | — | R1 Gi0/0/1 `10.0.0.1`, SCCP port 2000 |

All three new VLANs are advertised in OSPF from the MLS, so R1 knows how to reach the phones.

| Phone | Switch | MAC | Extension |
|---|---|---|---|
| ephone 2 | S1 `Gi1/0/3` | `189C.5DB7.A3C7` | 1001 |
| ephone 1 | S2 `Fa0/3` | `20BB.C093.C8BB` | 1002 |

## Physical port map (new links)

| Link | Port A | Port B | Mode |
|---|---|---|---|
| Phone 1001 | S1 `Gi1/0/3` | Phone SW port | Access VLAN 10, voice VLAN 40, PoE |
| OptiPlex | Phone 1001 PC port | OptiPlex NIC | VLAN 10 through the phone |
| Phone 1002 | S2 `Fa0/3` | Phone SW port | Access VLAN 20, voice VLAN 40, PoE |
| T480 | Phone 1002 PC port | T480 NIC | VLAN 20 through the phone |
| AP | MLS `Gi1/0/9` | AP Ethernet port | Access VLAN 50, PoE+ (shut down while wireless is paused) |

## Design decisions

- **Phones on the access switches, not the MLS.** In a company, end devices plug into access switches, and the core switch only routes. S1 and S2 both have PoE, so they can power the phones.
- **Voice VLAN instead of a separate access port.** One cable to each desk carries both the phone and the PC.
- **CME on R1.** The ISR4331 already had the `uck9` license. CME stays on R1 even though R1 is now the edge router, so phone traffic crosses the firewall.
- **Phones set up by MAC address.** I started with `auto assign`, which hands out extensions as phones register. I switched to setting each phone's MAC by hand, so each extension stays tied to one phone, the way a company would do it.
- **MLS as the wireless controller.** The 3650 can act as a controller (Converged Access) with an `apcount` evaluation license, so I didn't need to buy a separate WLC.

## Steps

### 1. Voice VLAN on the switches

**MLS** ([full config](../configs/MLS-3650-day5.cfg)):
```
vlan 40
 name VOICE
interface Vlan40
 ip address 10.0.40.1 255.255.255.0
 ip helper-address 10.0.10.10
interface GigabitEthernet1/0/1
 switchport trunk allowed vlan add 40
interface GigabitEthernet1/0/3
 switchport trunk allowed vlan add 40
router ospf 1
 network 10.0.40.0 0.0.0.255 area 0
```

**S1** ([full config](../configs/S1-2960x-day5.cfg)) and **S2** ([full config](../configs/S2-2960c-day5.cfg)) are the same idea. S2 uses `Fa0/x` port names:
```
vlan 40
 name VOICE
interface GigabitEthernet1/0/1        (S2: FastEthernet0/1)
 switchport trunk allowed vlan add 40
interface GigabitEthernet1/0/3        (S2: FastEthernet0/3)
 switchport voice vlan 40
```

`add` matters. Without it, `switchport trunk allowed vlan 40` replaces the list and VLANs 10 and 20 stop crossing the trunk.

### 2. DHCP scope and option 150 on the DC

- New scope `VLAN40`: `10.0.40.10–50`, router `10.0.40.1`, DNS `10.0.10.10`
- IPv4 → Set Predefined Options → added option **150** (TFTP Server, IP address, array)
- VLAN40 scope options: option 150 = `10.0.0.1`

![New scopes](../images/day5/day5-dc-new-scopes.png)
![VLAN 40 scope options](../images/day5/day5-dc-vlan40-option150.png)

### 3. OPNsense rules

The phones talk to CME through the firewall. Final rules:

| Interface | Protocol | Source | Destination | Port | Why |
|---|---|---|---|---|---|
| LAN | UDP | `10.0.40.0/24` | `10.0.0.1` | any | TFTP (phone config files) |
| LAN | TCP | `10.0.40.0/24` | `10.0.0.1` | 2000 | SCCP (phone registration) |
| LAN | TCP | `10.0.40.0/24` | `10.0.0.1` | 6970 | Phones try HTTP for config files first |
| WAN | UDP | `10.0.0.1` | `10.0.40.0/24` | any | TFTP replies from R1 |

![OPNsense voice rules](../images/day5/day5-opnsense-voice-rules.png)

### 4. CME on R1

R1 ([full config](../configs/R1-isr4331-day5.cfg)):
```
ip tftp source-interface GigabitEthernet0/0/1
telephony-service
 max-ephones 2
 max-dn 2
 protocol mode ipv4
 ip source-address 10.0.0.1 port 2000
 time-zone 3
 create cnf-files
ephone-dn 1
 number 1001
ephone-dn 2
 number 1002
ephone 1
 mac-address 20BB.C093.C8BB
 type 7945
 button 1:2
ephone 2
 mac-address 189C.5DB7.A3C7
 type 7945
 button 1:1
clock calendar-valid
```

- `ip tftp source-interface` was pointing at the management port, which is shut. The phones download their files from `10.0.0.1`, so I changed it to Gi0/0/1.
- `button 1:1` puts `ephone-dn 1` (1001) on the phone's first line button. The S1 phone gets 1001 and the S2 phone gets 1002.
- `protocol mode ipv4` stops the phones from waiting on IPv6 (DHCPv6 timeouts) while they start up.
- `time-zone 3` is Hawaiian time on the phones.
- `clock calendar-valid` was needed because `create cnf-files` complained that the clock wasn't set.

### 5. Plugging in the phones

S1 sees the phone through PoE and CDP:

![S1 PoE and CDP](../images/day5/day5-s1-phone-poe-cdp.png)

Both phones got VLAN 40 addresses, and the PCs behind them still got their normal VLAN 10 and 20 addresses. The OptiPlex could ping `8.8.8.8` through the phone. The phones then sat on "Registering" until I fixed the problems below.

![Phones stuck registering](../images/day5/day5-phones-registering.jpg)

After the fixes, both phones registered as 1001 and 1002, and I called 1002 from 1001 (photo at the top). `telnet 10.0.0.1 2000` on R1 shows "Open", so CME is listening:

![show ephone registered](../images/day5/day5-r1-ephone-registered.png)

### 6. Wireless (on hold)

**Controller mode on the MLS.** The MLS only had the `ipservices` license, so I turned on the 90-day `apcount` evaluation (25 APs, ends around 3 March 2027) and switched the MLS to controller mode:

```
license right-to-use activate apcount evaluation acceptEULA
wireless mobility controller          (needs a reload)
vlan 50
 name AP-MGMT
vlan 60
 name WIFI-CLIENTS
interface Vlan50
 ip address 10.0.50.1 255.255.255.0
 ip helper-address 10.0.10.10
interface Vlan60
 ip address 10.0.60.1 255.255.255.0
 ip helper-address 10.0.10.10
wireless management interface Vlan50
ap country US
interface GigabitEthernet1/0/9
 switchport access vlan 50
 switchport mode access
 spanning-tree portfast
```

![License before](../images/day5/day5-mls-license-before.png)
![apcount evaluation](../images/day5/day5-mls-apcount-eval.png)
![Mobility controller](../images/day5/day5-mls-mobility-controller-cmd.png)

**AP power and join.** The AP powered up on PoE+ and got `10.0.50.10` from the DC.

![AP on PoE](../images/day5/day5-mls-ap-poe.png)

The wireless management interface didn't take the first time (VLAN 0, `169.254.1.1`). I entered it again after VLAN 50 was up:

![Mobility summary, broken](../images/day5/day5-mls-mobility-summary-broken.png)
![Mobility summary, fixed](../images/day5/day5-mls-mobility-summary-fixed.png)

**Expired certificate.** The join failed with certificate errors. The AP's factory certificate expired on 26 Feb 2026 (the serial `FCW2009...` means it was built in early 2016, and these certificates last 10 years). My MLS has no option to ignore expired AP certificates, so I set the MLS clock back to 1 Jan 2026. After that, the AP joined.

![Expired certificate](../images/day5/day5-mls-ap-cert-expired.png)
![AP joined, downloading](../images/day5/day5-mls-ap-downloading.png)

**Stuck downloading.** The AP stayed on "Downloading" for over an hour and kept losing its heartbeat to the MLS. `show ap name ... config general` showed it runs **AireOS 8.3.143.0**, so it came from a standalone AireOS WLC. It has to switch to the MLS's Converged Access 3.7.5E software, and that download keeps failing partway.

![AP logs](../images/day5/day5-mls-ap-logs.png)

I paused wireless here: shut down `Gi1/0/9` and set the MLS clock back to the real time. The controller config, VLANs 50/60 and the evaluation license are still saved.

## What I built and verified

- Voice VLAN 40 on the MLS, S1 and S2, carried on both trunks and advertised in OSPF
- Phones on the access switches with PoE, and the PCs behind them still on their own data VLANs
- DHCP scope with option 150 on the DC
- OPNsense rules for TFTP, SCCP and HTTP config downloads, including the TFTP return traffic
- CME on R1 with two extensions and both phones set up by MAC address. Both phones registered and could call each other.
- MLS running as a wireless controller with an `apcount` evaluation, VLANs 50 and 60, and the AP joined (after the clock workaround) but not registered yet

## Problems and lessons

- **TFTP replies were blocked by the firewall.** The phone asks R1 on UDP 69, but R1 answers from a random port. OPNsense didn't match that reply to the request, so it blocked it on WAN. On R1, `debug tftp events` showed the phone asking for the same file every 4 seconds, and Live View showed the blocks. The fix was a WAN rule for UDP from `10.0.0.1` to VLAN 40 and opening the LAN TFTP rule to any port.

  ![TFTP replies blocked](../images/day5/day5-opnsense-tftp-blocked.png)

- **The phones' status messages helped.** Settings → Status → Status Messages showed the phone downloading `XMLDefault.cnf.xml`, which proved TFTP was fixed. "File Not Found: SEP...cnf.xml" and "No Trust List Installed" are normal with CME.

  ![Phone status messages](../images/day5/day5-phone-status-messages.jpg)

- **CME wasn't listening on port 2000.** The config was right and the phones downloaded their files, but `telnet 10.0.0.1 2000` from R1 was refused, and `show ephone` stayed empty. `shutdown` / `no shutdown` under `telephony-service` restarted it, and the phones registered.

  ![Port 2000 refused](../images/day5/day5-r1-port2000-refused.png)

- **Unsaved changes were lost after a full power-off.** When I turned everything back on, the phones got stuck on "Configuring IP". The MLS had lost `interface Vlan40`, VLAN 40 on both trunks and the OSPF network for VLAN 40, because I never ran `write memory` on it. R1 also had the Day 4 static routes back for the same reason. Re-adding the config and saving on every device fixed it. Now I run `write memory` on R1, the MLS, S1 and S2 before powering off.
- **CME's port 2000 listener didn't come back after a power-up.** After the restart I had to do `shutdown` / `no shutdown` under `telephony-service` again. My guess is that CME starts before `Gi0/0/1` is up (that link depends on the OPNsense VM, which boots later).
- **Auto assign didn't survive the reboot.** `ephone 2` came back with no MAC address, so `reset` failed with "mac address not configured". I set both MACs by hand and saved. Use `reset all` under `telephony-service` to restart every phone.
- **The DHCP console doesn't refresh on its own.** A phone had `10.0.40.10` while the lease list looked empty. Pressing F5 showed it.
- **Startup order matters.** If the phones boot before the DC VM, they get no address. Order: main PC with the DC and OPNsense VMs → R1 → switches and phones.
- **Used phones remember their old system.** Before registering, the phones still showed an old extension (4014) and a 2014 date, and one phone was trying to register to `10.1.1.1`. Once they got the new config from CME, that went away without a factory reset.
- **`show ephone registered` only works on R1.** It's a CME command, not a switch command.
- **The AP certificate expired.** APs from around 2016 have factory certificates that expired in 2026. Setting the controller's clock back works, but it's a lab workaround only.
- **AireOS vs Converged Access.** The AP was running AireOS 8.3. Moving it to the MLS's older Converged Access software means a downgrade, and that keeps failing. An AireOS WLC (like a 2504 or 3504) would let it join without changing software.
- **My "console cable" was the wrong one.** The blue cable is USB to USB-mini, which works on the MLS's USB console port but not the AP's RJ-45 console port. I need a USB to RJ-45 console cable to troubleshoot the AP.
- **The DC VM was shutting itself off when idle.** If it's off when a device reboots, that device gets no DHCP lease. I need to keep it running.


## Files for Day 5

```
day5/README.md                 this file
configs/MLS-3650-day5.cfg      sanitized MLS running config (password hashes removed)
configs/R1-isr4331-day5.cfg    R1 running config (certificate blobs removed)
configs/S1-2960x-day5.cfg      S1 running config (certificate blob removed)
configs/S2-2960c-day5.cfg      S2 running config (certificate blob removed)
diagrams/day5-topology.png     topology diagram
diagrams/day5-topology.pkt     Packet Tracer file
images/day5/day5-*             screenshots and photos used above
```
