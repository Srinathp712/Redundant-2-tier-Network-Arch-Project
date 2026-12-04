# Redundant-2-tier-Network-Arch-Project

## -> Objective
### This is a Enterprise Dual-Branch Redundant Network Design developed in Cisco Packet Tracer.
Designed and implemented a loop-free, high-availability two-tier enterprise network connecting two branch offices across a ISP core using Multi-Area OSPF, eBGP, SVIs, HSRP, and Rapid PVST+, DHCP Relay. Enforced department isolation via Extended ACLs and SSH device access exclusively to the Management VLAN.

## -> Network Topology-
![Network topology](https://github.com/Srinathp712/Redundant-2-tier-Network-Arch-Project/blob/d820a02a3cd4eb306bdefb5005d1830140aa1ba9/Screenshot%202026-12-04%20112512.png)

## -> Whole Project description
### BRANCH-1 --
### VLANS--
```
vlan 10(Management)/int-f0/3  ,pc1     /GW-virtual-ip(hsrp)- 10.1.1.1/28  /NID- 10.1.1.0/28
vlan 20(HR)        /int-f0/4-5,pc2-3   /GW-virtual-ip(hsrp)- 10.1.1.17/28 /NID- 10.1.1.16/28
vlan 30(Sales)     /int-f0/6-8,pc4-6   /GW-virtual-ip(hsrp)- 10.1.1.33/28 /NID- 10.1.1.32/28
vlan 40(Finance)   /int-f0/3-4,pc8-9   /GW-virtual-ip(hsrp)- 10.1.1.49/28 /NID- 10.1.1.48/28
vlan 50(IT)        /int-f0/5-8,pc10-13 /GW-virtual-ip(hsrp)- 10.1.1.65/28 /NID- 10.1.1.64/28

on MLS1--                       on MLS2--
vlan 10 GW/ip-10.1.1.2/28	vlan 10 GW/ip-10.1.1.3/28
vlan 20 GW/ip-10.1.1.18/28	vlan 20 GW/ip-10.1.1.19/28
vlan 30 GW/ip-10.1.1.34/28	vlan 30 GW/ip-10.1.1.35/28
vlan 40 GW/ip-10.1.1.50/28	vlan 40 GW/ip-10.1.1.51/28
vlan 50 GW/ip-10.1.1.66/28	vlan 50 GW/ip-10.1.1.67/28
```
### BRANCH-2 --
```
vlan 10(Management)/int-f0/3  ,pc1     /GW-virtual-ip(hsrp)- 20.1.1.1/28  /NID- 20.1.1.0/28
vlan 20(HR)        /int-f0/4-5,pc2-3   /GW-virtual-ip(hsrp)- 20.1.1.17/28 /NID- 20.1.1.16/28
vlan 30(Sales)     /int-f0/6-8,pc4-6   /GW-virtual-ip(hsrp)- 20.1.1.33/28 /NID- 20.1.1.32/28
vlan 40(Finance)   /int-f0/3-4,pc8-9   /GW-virtual-ip(hsrp)- 20.1.1.49/28 /NID- 20.1.1.48/28
vlan 50(IT)        /int-f0/5-8,pc10-13 /GW-virtual-ip(hsrp)- 20.1.1.65/28 /NID- 20.1.1.64/28

on MLS1--                       on MLS2--
vlan 10 GW/ip-20.1.1.2/28	vlan 10 GW/ip-20.1.1.3/28
vlan 20 GW/ip-20.1.1.18/28	vlan 20 GW/ip-20.1.1.19/28
vlan 30 GW/ip-20.1.1.34/28	vlan 30 GW/ip-20.1.1.35/28
vlan 40 GW/ip-20.1.1.50/28	vlan 40 GW/ip-20.1.1.51/28
vlan 50 GW/ip-20.1.1.66/28	vlan 50 GW/ip-20.1.1.67/28
```
### Spanning-tree--

->on MLS1 i made vlan10,20,30 as root primary and rest secondary. bcz i want MLS1 as root bridge for these vlans.
->on MLS2 i made lan 40,50 as root primary and rest secondary. bcz i want MLS2 as root bridge for these vlans.
->Used rapid pvst on 4 switches.
->Enabled port-fast and BPDU guard on every port (on SW1 and Sw2), except the ports that are connected to others switches.

### HSRP--

(cisco packet tracer won't support decrement value for track, so configured priority as 105)

#### ->i config priority 105 for vlan 10,20,30 on MLS1, bcz i want to flow these vlan traffics via MLS1.
#### ->i config priority 105 for vlan 40,50 on MLS2, bcz i want to flow these vlan traffics via MLS2.
#### ->Given track command for each int vlan, for becoming router standby to active.

### OSPF---

#### -> btwen R3 & R4 area 0, remaining all subnets are under area 1
#### -> set passive-interface default in ospf 1, except links connected  to other routers.
#### -> ip route 10.1.1.0 255.255.255.0 null0 explanation --
#### -> on R3 & R4 ip route 10.1.1.0 255.255.255.0 null 0 is used.
bcz we configured bgp on ISP side, so bgp wont advertise a subnet unless that subnet already exits in routers routing table.(we can also give 5 network statements like net 10.1.1.0 mask 255.255.255.240 but it results big routing table.so with one command we can get same result instead of 5.

#### And also Stops BGP Route Flapping: If SW1 reboots or a VLAN goes down inside Branch 1, 10.1.1.16/28 disappears from OSPF. With Option 1, R3 and R4 have to send BGP Withdrawal/Update messages across the entire ISP every time a VLAN blinks. With the /24 summary, the ISP never notices internal VLAN blips.)


#### -> mention default static route on R3 & R4( ip route 0.0.0.0 0.0.0.0 100.1.1.2 and 100.2.2.2

#### -> Enable default-information originate under router ospf 1 on R3 & R4--

The Problem: i typed ip route 0.0.0.0 0.0.0.0 ... on R3 and R4, so R3 and R4 know how to reach the internet/Branch 2—but MLS1 and MLS2 still don't know!
What This Command Does: default-information originate tells R3 and R4: "Take my static default route (0.0.0.0/0) and announce it down into OSPF so MLS1 and MLS2 automatically know to send all unknown/external traffic up to me."
Bonus Safety Feature: If R3's cable to R1 (Gi0/0) unplugs, R3's static route disappears, and R3 immediately stops telling MLS1/MLS2 to send internet traffic its way.

#### -> **Cisco packet tracer doesn't supported ibgp so no need to give next-hop-self.** (ebgp can learn the routes and changes the next-hop ip automatically).

#### -> Follow this, only if ibgp is supported-- on R3 & R4 give next-self-hop.(bcz R1 & R2 receive any updates from routers that are not directly connected, then R1 & R2 doesn't know the routes to reach the destination)
	ex:R2 receives the routes from R4, so R4 stamps its own ip(100.1.1.2) as next-hop, and R2 knows how to reach it, bcz it is directly connected. but if R2 advertise same route to R1, if next-hop-self is not enabled, then R2 dvertise same routes to R1 with same next-hop ip as 100.2.2.2, which R1 doesn't know the route.

### EBGP--

#### -> EBGP is configured on isp side.
#### -> Routers on isp, only have 10.1.1.0/24, 20.1.1.0/24 routes. which will cover whole branch1 and branch 2 routes.
#### -> If ISP routers receives the packet, it simply forward to edge router, bcz 10.1.1.0/24 and 20.1.1.0/24 routes are learnt by edge routers only. then edge routers will have a route in ospf routing table.

### ACL's

#### -> ACL is applied on each SVI vlan, except interface vlan 10.
#### -> each acl deny other vlan subnet(means all departments are isolated, except management)
#### -> here, each department can't communicate with other dept. Only management dept can communicate with all depts.
```
MLS1(config)#ip access-li ex acl-v20
MLS1(config-ext-nacl)#deny icmp any 10.1.1.0 0.0.0.15 echo
MLS1(config-ext-nacl)#deny icmp any 20.1.1.0 0.0.0.15 echo
MLS1(config-ext-nacl)#deny ip any 10.1.1.32 0.0.0.15
MLS1(config-ext-nacl)#deny ip any 10.1.1.48 0.0.0.15
MLS1(config-ext-nacl)#deny ip any 10.1.1.64 0.0.0.15
MLS1(config-ext-nacl)#deny ip any 20.1.1.32 0.0.0.15
MLS1(config-ext-nacl)#deny ip any 20.1.1.48 0.0.0.15
MLS1(config-ext-nacl)#deny ip any 20.1.1.64 0.0.0.15
MLS1(config-ext-nacl)#permit ip any any
MLS1(config-ext-nacl)#ex

MLS1(config-if)#int vlan 20
MLS1(config-if)#ip access-group acl-v20 in
```
### SSH--

#### -> ssh is enabled on all routers and mls
#### -> only management is allowed to access the devices through ssh.(bcz under lines(line vty) we configured acl(standard acl)).
```
R5(config)#ip domain na cisco.com
R5(config)#use cisco pri 15 pass cisco
R5(config)#crypto key gen rsa gen mod 1024
The name for the keys will be: R5.cisco.com

% The key modulus size is 1024 bits
% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]
*Mar 6 5:58:43.671: %SSH-5-ENABLED: SSH 1.99 has been enabled

R5(config)#access-li 10 permit 20.1.1.0 0.0.0.15
R5(config)#lin v 0 2
R5(config-line)#access-class 10 in
R5(config-line)#transport input ssh
R5(config-line)#login local
R5(config-line)#
R5(config-line)#exit
R5(config)#
````
===========================================================================================================================================================================================

### ->End-to-End Packet Flow (10.1.1.4(pc1) → 20.1.1.4(pc1))


1. Branch 1 PC1 (10.1.1.4, VLAN 10)

• Subnet Check: PC1 compares 20.1.1.4 against its own subnet (10.1.1.0/28). Different network → must send to its Default Gateway (10.1.1.1, the HSRP Virtual IP).
• ARP: PC1 ARPs for 10.1.1.1. Because MLS1 is HSRP Active for VLAN 10, MLS1 replies with the HSRP Virtual MAC (0000.0c07.ac0a).
• Encapsulation:
	• L3 Header: Src IP: 10.1.1.4 | Dst IP: 20.1.1.4
	• L2 Header: Src MAC: PC1 | Dst MAC: HSRP_VIP_10 (MLS1)

2. Access Switch SW1 (Layer 2 Switching)

• 802.1Q Tagging: SW1 receives the frame on its VLAN 10 access port, adds an 802.1Q VLAN 10 tag, and looks up HSRP_VIP_10 in its MAC table.
• STP Path: Because MLS1 is the Root Bridge for VLAN 10, SW1's uplink to MLS1 is Root FWD (while its link to MLS2 is Altn BLK). SW1 forwards the tagged frame straight to MLS1.

3. Distribution Switch MLS1 (First Layer 3 Routing Hop)

• De-encapsulation: MLS1 strips the 802.1Q VLAN 10 tag and sees its own HSRP Virtual MAC (0000.0c07.ac0a), so it opens the Layer 3 IP packet.
• Routing Lookup: MLS1 checks its routing table for 20.1.1.4 → matches O*E2 0.0.0.0/0 (the default route injected by R3 and R4 via OSPF, load-balanced across Fa0/1 to R3 and Fa0/2 to R4). Suppose CEF picks R3 (192.168.1.2).
• Re-encapsulation: MLS1 builds a brand-new Layer 2 Ethernet header (no VLAN tag, since Fa0/1 is no switchport):
	• L3 Header: Src IP: 10.1.1.4 | Dst IP: 20.1.1.4 (IPs stay untouched!)
	• L2 Header: Src MAC: MLS1_Fa0/1 | Dst MAC: R3_Gi2/0

4. Branch 1 Edge Router R3 (WAN Exit)

• De-encapsulation & Routing: R3 strips the L2 header from MLS1, looks up 20.1.1.4, and matches its Static Default Route (0.0.0.0/0 via Gi0/0 → 100.1.1.2).
• Re-encapsulation:
	• L2 Header: Src MAC: R3_Gi0/0 | Dst MAC: R1_ISP

5. ISP Core (R1 → R2 via eBGP)

• R1 (AS 3): Strips the L2 header from R3 and checks its BGP routing table for 20.1.1.4.
	• If R5 (Branch 2) connects directly to R1: R1 sees B 20.1.1.0/24 directly via R5 and sends it straight to R5.
	• If R1 sends via R2 (AS 4): R1 rewrites the L2 header (Src MAC: R1 → Dst MAC: R2) over the 200.1.1.0/30 link, and R2 looks up B 20.1.1.0/24 and forwards it to Branch 2's edge router (R5 or R6).

6. Branch 2 Edge Router (R5 or R6)

• De-encapsulation & Routing: Strips the ISP L2 header and checks its OSPF routing table for 20.1.1.4 → matches O 20.1.1.0/28 learned from MLS3 (Active gateway for VLAN 10 in Branch 2).
• Re-encapsulation: Sends the packet down its routed /30 link (Src MAC: R5 → Dst MAC: MLS3).

7. Branch 2 Distribution Switch MLS3 (Final Layer 3 Routing Hop)

• De-encapsulation & Routing: Strips the /30 L2 header, sees 20.1.1.4 is Directly Connected (C) on Vlan10, and ARPs on VLAN 10 for 20.1.1.4's MAC address.
• 802.1Q Encapsulation: Adds an 802.1Q VLAN 10 tag and sends the frame out its STP Forwarding trunk toward SW3:
	• L2 Header: Src MAC: MLS3_Vlan10 | Dst MAC: Branch2_PC1

8. Branch 2 Access Switch SW3 & Destination PC1 (20.1.1.4)

• SW3: Reads the VLAN 10 tag, strips it as it exits the access port, and delivers the frame to 20.1.1.4.
• Reply Journey (20.1.1.4 → 10.1.1.4): Destination PC1 swaps Src IP and Dst IP, sends the ICMP Echo Reply up to Branch 2's HSRP VIP (20.1.1.1 on MLS3), out R5/R6, across the ISP (R1/R2 matching B 10.1.1.0/24), into R3/R4, down to MLS1 (O 10.1.1.0/28), and finally through SW1 back to your PC!

Notice the Key Takeaway

• Layer 3 (Src IP & Dst IP) stays identical from start to finish.
• Layer 2 (Src MAC & Dst MAC) gets stripped and rebuilt 7 separate times (once at every router and MLS hop), while switches (SW1, SW3) forward at Layer 2 without changing MACs or IPs!
	
==========================================================================================================================================================================================================================================================================================================================================================================================
