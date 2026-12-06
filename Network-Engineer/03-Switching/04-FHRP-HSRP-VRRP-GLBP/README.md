# First Hop Redundancy Protocols: HSRP, VRRP, GLBP

## Concepts checklist

- [ ] The default gateway problem
- [ ] What an FHRP does (virtual IP and virtual MAC)
- [ ] HSRP: roles, states, priority, preempt, timers, tracking, versions
- [ ] VRRP: master/backup, differences from HSRP
- [ ] GLBP: AVG/AVF and load balancing
- [ ] Comparison table (HSRP vs VRRP vs GLBP)
- [ ] Authentication and security
- [ ] Troubleshooting
- [ ] Labs 1 to 4 completed

---

## In simple words (read this first)

**Problem:** Every PC has **one default gateway** (the router it uses to leave the network). If that router dies, all PCs lose internet, even if you have a second router. PCs don't automatically switch to another gateway.

**Real-life picture:** A company has **one phone number** on its business card. Two receptionists sit behind it. Normally Receptionist A answers. If A leaves, B starts answering the **same number**, and callers don't notice.

**Solution, FHRP:** Two (or more) routers share a **virtual IP address** (and virtual MAC). PCs use the **virtual IP** as their gateway. One router is **Active** and answers; the other is **Standby** and waits. If the active one fails, the standby takes over the same virtual IP in seconds. **No change on the PCs.**

| Word | Simple meaning |
|---|---|
| **Virtual IP (VIP)** | The "shared phone number" used as the default gateway |
| **Active / Master** | The router currently doing the work |
| **Standby / Backup** | The router waiting to take over |
| **Priority** | A number for choosing the boss. **Higher wins** |
| **Preempt** | "If I am better, take the job back" |
| **Hello** | The "I'm alive" message |

**One-line summary:** FHRP = two routers pretend to be one gateway, so a router failure doesn't break the users.

---

## 1. The three protocols at a glance

| | **HSRP** | **VRRP** | **GLBP** |
|---|---|---|---|
| Full name | Hot Standby Router Protocol | Virtual Router Redundancy Protocol | Gateway Load Balancing Protocol |
| Standard | **Cisco proprietary** | **IEEE/IETF open standard** (RFC 5798) | **Cisco proprietary** |
| Roles | Active, Standby, (Listen) | **Master**, Backup | **AVG**, AVFs |
| Load balancing | Per group (using multiple groups) | Per group (using multiple groups) | **Built in**, all routers forward |
| Virtual MAC | 0000.0C07.ACxx (v1), 0000.0C9F.Fxxx (v2) | 0000.5E00.01xx | 0007.B400.xxyy |
| Multicast address | 224.0.0.2 (v1), **224.0.0.102** (v2) | **224.0.0.18** | 224.0.0.102 |
| Transport | UDP 1985 | IP protocol **112** | UDP 3222 |
| Hello / hold (default) | 3 s / 10 s | 1 s / ~3 s | 3 s / 10 s |
| Preempt (default) | **Off** | **On** | Off (for AVG) |
| Default priority | 100 | 100 | 100 |
| Max group number | 255 (v1), **4095** (v2) | 255 | 1023 |
| Uses the interface IP as VIP | No | **Yes** (can be the owner) | No |

---

## 2. HSRP (Hot Standby Router Protocol)

### How it works
1. Routers in the same **HSRP group** exchange **hello** messages
2. They elect an **Active** router (highest priority; if tied, **highest IP address**) and a **Standby** router (second best)
3. The active router **answers ARP requests** for the VIP with the **virtual MAC** and forwards PC traffic
4. If the active router stops sending hellos (**hold time 10 s**), the standby becomes active

### HSRP states
| State | Meaning |
|---|---|
| **Initial** | Starting up / interface just came up |
| **Learn** | Waiting to learn the VIP from the active router |
| **Listen** | Knows the VIP but is neither active nor standby |
| **Speak** | Sending hellos, taking part in the election |
| **Standby** | Next in line, monitors the active router |
| **Active** | Forwarding traffic for the VIP |

### Key settings
| Setting | Command | Notes |
|---|---|---|
| Virtual IP | `standby 1 ip 192.168.10.1` | Same on all routers in the group, in the same subnet |
| Priority | `standby 1 priority 110` | Default 100. Higher wins |
| **Preempt** | `standby 1 preempt` | **Not on by default**. Without it, a restarted higher-priority router does **not** retake the active role |
| Timers | `standby 1 timers 1 3` | Hello 1 s, hold 3 s (faster failover) |
| **Tracking** | `standby 1 track g0/0 20` | Lower priority by 20 if the tracked interface goes down |
| Authentication | `standby 1 authentication md5 key-string CISCO` | Prevents rogue routers |
| Version | `standby version 2` | Supports groups up to 4095, IPv6, millisecond timers |

### Basic HSRP configuration
```
! R1
interface g0/0
 ip address 192.168.10.2 255.255.255.0
 standby version 2
 standby 1 ip 192.168.10.1
 standby 1 priority 110
 standby 1 preempt
! R2
interface g0/0
 ip address 192.168.10.3 255.255.255.0
 standby version 2
 standby 1 ip 192.168.10.1
 standby 1 priority 100
 standby 1 preempt
```
PCs use **192.168.10.1** as the default gateway.

### Object tracking (decrement priority when the uplink fails)
```
track 1 interface g0/1 line-protocol          ! the WAN/uplink side
interface g0/0
 standby 1 track 1 decrement 20
```
If the active router loses its uplink, its priority becomes 90 (< 100), the standby preempts and takes over. **Needs preempt on the standby** to work.

For tracking an IP address (more reliable than interface state): use **IP SLA** with `track 2 ip sla 1 reachability`.

### HSRP versions
| | v1 | v2 |
|---|---|---|
| Group range | 0 to 255 | **0 to 4095** |
| Multicast | 224.0.0.2 | **224.0.0.102** |
| Virtual MAC | 0000.0C07.ACxx | **0000.0C9F.Fxxx** |
| IPv6 | No | **Yes** |
| Timers | Seconds | Also **milliseconds** |

Both ends of a group must use the **same version**.

### HSRP load sharing (multiple groups)
HSRP uses **one active router per group**. To use both routers, create **two groups** and make a different router active for each (for example VLAN 10 → R1 active, VLAN 20 → R2 active). PCs in each VLAN use the VIP of their group.

---

## 3. VRRP (Virtual Router Redundancy Protocol)

The **open standard** version (works with Cisco, Juniper, Huawei, Fortinet, Palo Alto, Linux).

| Point | VRRP detail |
|---|---|
| Roles | **Master** (forwards) and **Backup(s)** |
| Election | **Highest priority** (default 100). If tied, **highest IP**. The router that **owns the virtual IP** (the VIP equals its interface IP) has priority **255** and is always master |
| Preempt | **On by default** |
| Hello | **1 second** (advertisement). Master-down timer ≈ 3 × hello + skew ≈ 3.6 s |
| Virtual MAC | 0000.5E00.01 + group ID (hex) |
| Transport | IP protocol 112, multicast **224.0.0.18** |
| Backups | Only the master sends advertisements (HSRP: standby also sends hellos) |

### Configuration (Cisco IOS)
```
! R1
interface g0/0
 ip address 192.168.1.2 255.255.255.0
 vrrp 1 ip 192.168.1.1
 vrrp 1 priority 120
 vrrp 1 preempt
 vrrp 1 track 1 decrement 30
! R2
interface g0/0
 ip address 192.168.1.3 255.255.255.0
 vrrp 1 ip 192.168.1.1
 vrrp 1 priority 100
```
On newer IOS-XE use the `fhrp` or `vrrp 1 address-family ipv4` syntax:
```
interface g0/0
 vrrp 1 address-family ipv4
  address 192.168.1.1 primary
  priority 120
```

---

## 4. GLBP (Gateway Load Balancing Protocol)

HSRP and VRRP waste the standby router (it sits idle). **GLBP** lets **all routers forward traffic** for the same virtual IP.

### Roles
| Role | Meaning |
|---|---|
| **AVG** (Active Virtual Gateway) | The **boss**: elected by highest priority (then highest IP). It answers **ARP requests** for the VIP, handing out **different virtual MACs** to different clients |
| **AVF** (Active Virtual Forwarder) | A router that **forwards** traffic using one virtual MAC. Up to **4 AVFs** per group |
| **Standby AVG** | Backup for the AVG |

### How load balancing happens
- All PCs use the **same VIP** as the gateway
- When a PC sends an ARP request for the VIP, the AVG replies with the **virtual MAC of a different router** each time
- So PC1 uses R1, PC2 uses R2, PC3 uses R3, and so on

### Load-balancing methods
| Method | Behavior |
|---|---|
| **Round-robin** (default) | Each ARP request gets the next AVF's MAC |
| **Weighted** | Routers get traffic in proportion to their configured **weight** |
| **Host-dependent** | The same host always gets the same AVF MAC (consistent path, good for NAT/stateful devices) |

### Configuration
```
interface g0/0
 ip address 192.168.1.2 255.255.255.0
 glbp 1 ip 192.168.1.1
 glbp 1 priority 110
 glbp 1 preempt
 glbp 1 load-balancing round-robin
 glbp 1 weighting 100
 glbp 1 weighting track 1 decrement 30
```
Failure: if an AVF fails, another router takes over its virtual MAC after the **redirect/timeout timers** (default 600 s redirect, 14400 s timeout) so traffic continues.

### Limits
- Cisco proprietary; less common today (many designs use VSS/vPC/stack or routing at the access layer)
- Not supported on all platforms

---

## 5. Comparison: when to use which?

| Need | Use |
|---|---|
| Multi-vendor network | **VRRP** |
| Cisco-only, simple redundancy | **HSRP** |
| Cisco-only, use all gateways | **GLBP** (or multiple HSRP groups) |
| IPv6 gateway redundancy | HSRP v2, VRRPv3 |
| Fast failover | Short timers (sub-second with BFD or millisecond timers) |
| Modern campus | Often replaced by **routed access** (L3 to the access layer) or **VSS/vPC/stacking** where the pair acts as one |

---

## 6. FHRP and STP: align them

For best traffic flow, the **STP root bridge** and the **HSRP active router** for a VLAN should be on the **same switch/router**. Otherwise traffic can take a longer path (PC → switch → across the inter-switch link → active router).

Example: SW1 = root for VLAN 10 and HSRP active for VLAN 10. SW2 = root for VLAN 20 and HSRP active for VLAN 20.

---

## 7. Security and best practices

- Use **authentication** (MD5 key-chain or text in labs) so a rogue device can't join the group and become active
- Set **preempt** (with a delay: `standby 1 preempt delay minimum 60`) so a recovering router waits until routing has converged
- Use **tracking** of uplinks so traffic isn't sent to a router with a dead WAN
- Limit FHRP hellos to the VLAN (don't leak). Use **ACLs/VACLs** on access ports so users cannot send FHRP packets
- Set the VIP **different** from interface IPs (HSRP/GLBP); in VRRP the VIP can be the real IP

---

## Key commands

```
show standby brief                       ! quick HSRP view
show standby                             ! full HSRP details (VIP, timers, MAC, state)
show vrrp brief
show vrrp
show glbp brief
show glbp
show track
show ip interface g0/0 | include Virtual
show arp                                 ! the VIP and its virtual MAC
debug standby events/errors (carefully)
show running-config | section standby
```

### Reading `show standby brief`
```
Interface  Grp  Pri P State    Active    Standby   Virtual IP
Gi0/0      1    110 P Active   local     192.168.10.3  192.168.10.1
```
`P` means preempt is configured.

### Troubleshooting checklist
1. **Both routers show Active (split brain):** hellos aren't reaching each other (VLAN mismatch, trunk/ACL blocking multicast, wrong VIP subnet, different group or version, authentication mismatch)
2. **Standby router shows Init/Listen:** check connectivity, versions, interface up
3. **Wrong router is active:** priority and **preempt** (not set), tie → highest IP wins
4. **Failover does not happen when the uplink fails:** tracking not configured, or the **standby has no preempt**, or decrement too small
5. **Slow failover:** default timers (10 s hold). Tune the timers or use BFD
6. **Duplicate IP** message: the VIP is the same as a real IP (HSRP/GLBP)
7. **PC can't reach the gateway:** wrong VIP, wrong mask, PC in a different VLAN
8. **STP blocking** the path between the two routers (and their hellos)
9. **HSRP version mismatch** (v1 vs v2)
10. **Asymmetric traffic:** STP root differs from the active gateway

---

## Labs

All labs work in **Packet Tracer**, **CML** or **EVE-NG**.

### Lab 1: Basic HSRP (active/standby)

**Topology**

<img width="886" height="1052" alt="lab1-topology" src="https://github.com/user-attachments/assets/11f97d3c-5395-434c-befe-3c7a7310268c" />


| Device | Interface | IP address |
|---|---|---|
| R1 | Gi0/0 (LAN) | 192.168.10.2/24 |
| R2 | Gi0/0 (LAN) | 192.168.10.3/24 |
| Virtual IP | HSRP group 1 | **192.168.10.1** |
| PC1 | | 192.168.10.11/24, gateway 192.168.10.1 |
| Server / loopback | R1 and R2 uplink | 8.8.8.8 (loopback on the upstream router) |

**Config:** as in section 2 (R1 priority 110 with preempt, R2 priority 100).

**Verify**
- `show standby brief`: R1 Active, R2 Standby
- PC1 pings 8.8.8.8; `tracert` shows R1 as the first hop
- On PC1 `arp -a`: virtual MAC `0000.0c07.ac01` (v1) or `0000.0c9f.f001` (v2)

**Experiments**
- Shut R1's LAN interface during a continuous ping (`ping -t`): count the lost packets (about 10 s with default timers)
- Change the timers to `1 3` and repeat
- Remove `preempt` from R1, reload it and see that it comes back as **standby**
- Make both routers priority 100 and see that the **higher IP** becomes active

### Lab 2: HSRP load sharing and tracking (two VLANs)

**Topology**

<img width="1036" height="1052" alt="lab2-topology" src="https://github.com/user-attachments/assets/3b29dcf3-0522-4df9-aafb-23ac0a77d0b6" />


**Design**
| VLAN | Subnet | VIP | Active | Standby |
|---|---|---|---|---|
| 10 | 192.168.10.0/24 | .1 (group 10) | R1 (priority 110) | R2 |
| 20 | 192.168.20.0/24 | .1 (group 20) | R2 (priority 110) | R1 |

**Config (R1; mirror it on R2 with priorities swapped)**
```
track 1 interface g0/1 line-protocol
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.2 255.255.255.0
 standby version 2
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 track 1 decrement 20
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.2 255.255.255.0
 standby version 2
 standby 20 ip 192.168.20.1
 standby 20 priority 90
 standby 20 preempt
```
**Verify:** `show standby brief` shows R1 active for group 10 and R2 active for group 20. Both routers carry traffic.

**Experiments**
- Shut R1's WAN interface (g0/1): R1's priority for group 10 drops to 90 and **R2 takes over** group 10
- Restore it: R1 takes group 10 back (preempt)
- Align STP: `spanning-tree vlan 10 root primary` on the switch connected closest to R1 (if you have two switches)

### Lab 3: VRRP

**Topology**

<img width="978" height="748" alt="lab3-topology" src="https://github.com/user-attachments/assets/2dd6c48f-e27b-4c27-b8f8-c94d734529cd" />


| Device | Interface | IP |
|---|---|---|
| R1 | Gi0/0 | 192.168.1.2/24 |
| R2 | Gi0/0 | 192.168.1.3/24 |
| VIP | VRRP group 1 | 192.168.1.1 |

**Steps**
1. Configure VRRP as in section 3 (R1 priority 120, R2 100)
2. `show vrrp brief`: R1 = Master, R2 = Backup
3. Continuous ping from PC1; shut R1's interface, count lost packets (~3 to 4 s with default VRRP timers)
4. Bring R1 back. **Preempt is on by default**, so R1 retakes master
5. Compare the virtual MAC (`0000.5e00.0101`) and the multicast address (`224.0.0.18`)
6. Try the case where the **VIP equals R1's real interface IP**: R1 becomes the owner with priority 255

### Lab 4: GLBP load balancing

**Topology**

<img width="1542" height="700" alt="lab4-topology" src="https://github.com/user-attachments/assets/f81bed50-df53-44b0-94c6-f0d0ba1ed5ee" />


**Config (all three routers; R1 gets the highest priority)**
```
interface g0/0
 ip address 192.168.1.x 255.255.255.0
 glbp 1 ip 192.168.1.1
 glbp 1 priority 110      ! R1 only
 glbp 1 preempt
 glbp 1 load-balancing round-robin
```
**Verify**
- `show glbp brief`: R1 is the AVG; each router is an AVF with its own virtual MAC
- On each PC `arp -a`: **different virtual MACs** for the same gateway IP
- Shut one AVF and see another router take over its virtual MAC

**Experiments**
- Change to `host-dependent` and check that each PC keeps the same MAC
- Use `weighted` with different weights and see the traffic split
- Add `glbp 1 weighting track` and see the weight decrease when an uplink fails

**Bonus labs**
- Configure **HSRP authentication** (MD5) with mismatched keys and see both routers become active (split brain)
- Use **IP SLA tracking** to the ISP gateway instead of interface line protocol
- Run HSRP **IPv6** (`standby version 2`, `standby 1 ipv6 autoconfig`)
- Combine with **EtherChannel** and **STP root alignment** in a full dual-core design

---

## Interview questions

### Basics

1. **What is FHRP and why is it needed?**
   Protocols that give hosts a redundant default gateway through a shared virtual IP, so a router failure doesn't stop traffic.

2. **Name the FHRPs.**
   HSRP, VRRP, GLBP (Cisco: HSRP, GLBP; standard: VRRP).

3. **What is a virtual IP and a virtual MAC?**
   The shared gateway address and its MAC, answered by the active/master router. Hosts use the VIP as their default gateway.

4. **What do hosts need to change when the active router fails?**
   Nothing. The VIP and virtual MAC move to the standby router.

5. **Which multicast addresses do they use?**
   HSRP v1 224.0.0.2, HSRP v2 224.0.0.102, VRRP 224.0.0.18, GLBP 224.0.0.102.

### HSRP

6. **What are the HSRP roles?**
   Active, standby, and listening routers.

7. **How is the active router elected?**
   Highest priority; tie broken by highest IP address.

8. **What is the default HSRP priority? Timers?**
   Priority 100; hello 3 s, hold 10 s.

9. **What is preempt?**
   Allows a higher-priority router to take back the active role. Not enabled by default in HSRP.

10. **A router with a higher priority comes back but doesn't become active. Why?**
    Preempt isn't configured.

11. **What is HSRP tracking?**
    Reducing the router's priority when a tracked object (an interface or IP SLA) fails, so the standby takes over. The standby needs preempt.

12. **What are the HSRP states?**
    Initial, learn, listen, speak, standby, active.

13. **HSRP v1 vs v2?**
    v2 supports 4096 groups, IPv6, millisecond timers, and uses 224.0.0.102 and a different virtual MAC.

14. **What is the HSRP virtual MAC?**
    0000.0C07.ACxx (v1) and 0000.0C9F.Fxxx (v2), where xx is the group number.

15. **How do you load-share with HSRP?**
    Configure multiple groups and make a different router active for each (per VLAN).

16. **What transport does HSRP use?**
    UDP port 1985.

17. **Can the HSRP VIP be the same as a router's interface IP?**
    No, use a separate IP address in the same subnet.

### VRRP

18. **What is VRRP?**
    An open standard FHRP (RFC 5798) with a master and backup routers.

19. **How does VRRP differ from HSRP?**
    Open standard, master/backup roles, preempt on by default, 1 s hello, IP protocol 112 and multicast 224.0.0.18, and the VIP can be the router's own IP.

20. **What happens if the VIP equals a router's interface IP in VRRP?**
    That router is the owner, with priority 255, and becomes master.

21. **When would you choose VRRP?**
    In multi-vendor networks or when an open standard is required.

### GLBP

22. **What is GLBP and how is it different?**
    A Cisco protocol that load-balances across all gateways using one VIP, by giving different virtual MACs to different clients.

23. **What are AVG and AVF?**
    The AVG answers ARP requests and assigns MACs. AVFs forward traffic using their virtual MAC.

24. **How many AVFs can a GLBP group have?**
    Up to 4.

25. **What load-balancing methods does GLBP offer?**
    Round-robin (default), weighted, host-dependent.

26. **What is the drawback of GLBP?**
    Cisco only, more complex, may cause uneven traffic and asymmetric paths with stateful devices.

### Design and troubleshooting

27. **Why align the STP root and the HSRP active router?**
    To avoid extra hops across the inter-switch link and suboptimal paths.

28. **Both routers think they are active. Why?**
    They aren't receiving each other's hellos: VLAN/trunk problems, ACL, multicast blocked, authentication or version mismatch, or different group numbers.

29. **How can failover be faster than 10 seconds?**
    Use shorter timers (`standby 1 timers msec 250 msec 750`) or BFD.

30. **How do you protect FHRP from rogue routers?**
    Use authentication (MD5), restrict ports, apply ACLs and enable port security/BPDU guard on access ports.

31. **The active router's WAN link is down but users still use it. What's missing?**
    Tracking of the uplink (with a priority decrement and preempt on the standby).

32. **What is the difference between HSRP and routing protocols for redundancy?**
    HSRP gives the **host** a redundant gateway. Routing protocols give routers redundant paths. Both are needed in a full design.

33. **How do you check which router is active and its virtual MAC?**
    `show standby brief`, `show standby` and `show arp` on a host or router.

34. **Which FHRP would you use for IPv6?**
    HSRP version 2 or VRRPv3 (also GLBP IPv6 on some platforms), along with IPv6 router advertisements.

35. **Why use `preempt delay`?**
    To let the recovering router finish routing convergence (OSPF/BGP) before it takes the active role, avoiding black-holed traffic.

36. **Do modern networks still need HSRP?**
    Often yes at distribution/core, but routed access, VSS/vPC and stacking are used to reduce the need. Many firewalls and WAN edges still use VRRP/HSRP/CARP-like protocols.

---

## My notes

Chetan Amminabhavi
