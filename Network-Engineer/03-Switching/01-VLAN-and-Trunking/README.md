# VLANs, Trunking, VTP and Inter-VLAN Routing

## Concepts checklist

- [ ] Broadcast domains and why VLANs exist
- [ ] VLAN types: data, voice, native, management, default
- [ ] Access ports vs trunk ports
- [ ] 802.1Q tagging and the native VLAN
- [ ] DTP (dynamic trunking) and how to disable it
- [ ] VTP modes, versions and the revision number danger
- [ ] Inter-VLAN routing: router on a stick, SVI (L3 switch), routed ports
- [ ] Voice VLAN
- [ ] Troubleshooting VLAN and trunk problems
- [ ] Labs 1 to 4 completed

---

## In simple words (read this first)

Think of a switch as an **office building** with 24 rooms (ports).

| Real-life idea | Networking meaning |
|---|---|
| Putting rooms into **departments** (Sales on floor 1, Engineering on floor 2) | **VLANs**: groups of ports that behave like separate networks |
| People in different departments can't walk into each other's floor | Devices in different VLANs **can't talk** without a router |
| A **lift/elevator** that carries people of all departments between buildings | A **trunk** link carrying many VLANs between switches |
| A **name badge** showing your department | The **802.1Q tag** (VLAN ID) on each frame |
| The **reception** that lets people go from one floor to another | A **router or Layer 3 switch** (inter-VLAN routing) |

**One-line summary:** VLAN = separate groups on one switch. Trunk = one cable carrying all groups. Router/L3 switch = lets the groups talk to each other.

---

## 1. Why VLANs?

A **VLAN (Virtual LAN)** splits one physical switch into multiple **logical broadcast domains**.

| Benefit | Explanation |
|---|---|
| Smaller broadcast domains | Less broadcast traffic, better performance |
| Security | Departments are separated (Finance, Guests, Servers) |
| Flexibility | Users can be grouped by function, not by location |
| Easier management | Policy (ACL, QoS) can be applied per VLAN |

**Key rules**
- Devices in **different VLANs cannot talk** to each other without a **Layer 3 device** (router or L3 switch)
- Each VLAN is normally mapped to **one IP subnet** (1 VLAN = 1 subnet)
- A VLAN is a **broadcast domain**; each switch port is its own **collision domain**

### VLAN ranges
| Range | Type | Notes |
|---|---|---|
| 1 | Default VLAN | All ports start here. Cannot be deleted or renamed |
| 2 to 1001 | **Normal range** | Stored in `vlan.dat` in flash |
| 1002 to 1005 | Reserved | Token Ring / FDDI. Cannot be deleted |
| 1006 to 4094 | **Extended range** | Stored in running-config; needs VTP transparent mode (VTP v1/v2) |

### VLAN types
| Type | Purpose |
|---|---|
| **Data VLAN** | Normal user traffic |
| **Default VLAN** | VLAN 1. All ports by default. Do not use for users |
| **Native VLAN** | Carries **untagged** traffic on an 802.1Q trunk (default VLAN 1) |
| **Management VLAN** | The VLAN with the switch's management IP (SVI) used for SSH/SNMP |
| **Voice VLAN** | Dedicated VLAN for IP phones (tagged), allows QoS |
| **Black hole VLAN** | Unused ports are parked here (shut down) for security |

---

## 2. Access ports and trunk ports

| | Access port | Trunk port |
|---|---|---|
| Carries | **One VLAN** (untagged) | **Multiple VLANs** (tagged) |
| Connects to | PC, printer, server, AP | Another switch, router, firewall, hypervisor |
| Frame tagging | No tag | 802.1Q tag (except native VLAN) |

### Create VLANs and access ports
```
vlan 10
 name SALES
vlan 20
 name ENGINEERING
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
```

### Configure a trunk
```
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q   ! only on switches that support ISL too
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate
```

### Voice VLAN
```
interface FastEthernet0/5
 switchport mode access
 switchport access vlan 10        ! PC data
 switchport voice vlan 150        ! IP phone (CDP/LLDP-MED tells the phone)
 mls qos trust cos
```
The phone's traffic is **tagged in VLAN 150**, the PC behind the phone is **untagged in VLAN 10**.

---

## 3. 802.1Q trunking

- Inserts a **4-byte tag** into the Ethernet frame, after the source MAC
- Tag fields: **TPID** (0x8100, 16 bits), **PCP** priority (3 bits, CoS), **DEI** (1 bit), **VLAN ID** (12 bits → 4096 VLANs, 4094 usable)
- Frame size grows from 1518 to **1522 bytes**; the FCS is recalculated
- **Native VLAN:** frames of this VLAN are sent **without a tag**. Both ends **must agree** on the native VLAN, otherwise traffic leaks between VLANs and CDP/STP logs a mismatch
- **ISL** is the old Cisco-proprietary trunking (encapsulates the whole frame, 30 bytes). It is deprecated; most modern switches support only 802.1Q

### Native VLAN best practices
- Change it from VLAN 1 to an **unused VLAN** (for example 99)
- Make it **the same on both ends**
- Do not use it for user traffic
- Prevents **VLAN hopping** by double tagging

### Allowed VLAN list
`switchport trunk allowed vlan` controls which VLANs cross the trunk (default all, 1-4094). Pruning unneeded VLANs limits broadcast and attack surface.
- `switchport trunk allowed vlan add 30` adds one VLAN
- `switchport trunk allowed vlan 10,20` **replaces** the entire list (a classic mistake that drops VLANs)

---

## 4. DTP (Dynamic Trunking Protocol)

Cisco-proprietary protocol that negotiates whether a link becomes a trunk.

| Mode | Behavior |
|---|---|
| `switchport mode access` | Always access; DTP is not sent (Cisco also stops negotiating) |
| `switchport mode trunk` | Always trunk, **still sends DTP frames** |
| `switchport mode dynamic desirable` | **Actively** tries to become a trunk |
| `switchport mode dynamic auto` | **Passively** becomes a trunk only if the other side asks (default on many older platforms) |
| `switchport nonegotiate` | Stops DTP frames (use with `mode trunk`) |

### Negotiation result
| | Auto | Desirable | Trunk | Access |
|---|---|---|---|---|
| **Auto** | Access | Trunk | Trunk | Access |
| **Desirable** | Trunk | Trunk | Trunk | Access |
| **Trunk** | Trunk | Trunk | Trunk | **Mismatch** |
| **Access** | Access | Access | **Mismatch** | Access |

**Auto + Auto = Access** (nobody asks). This is a very common interview question.

**Best practice:** hard-code `switchport mode access` or `switchport mode trunk` plus `switchport nonegotiate`. Leaving DTP on enables **switch spoofing attacks**.

---

## 5. VTP (VLAN Trunking Protocol)

Cisco-proprietary protocol that **synchronizes the VLAN database** (VLAN IDs and names, **not** port assignments) across switches over **trunks**.

### Modes
| Mode | Can create/edit VLANs | Sends updates | Applies received updates | Stores in |
|---|---|---|---|---|
| **Server** (default) | Yes | Yes | Yes | vlan.dat |
| **Client** | **No** | Forwards | Yes | vlan.dat |
| **Transparent** | Yes (local only) | **Forwards** only (v2) | **No** | running-config (and vlan.dat) |
| **Off** | Yes (local only) | **No** (does not forward) | No | |

### Key facts
- Switches must have the same **VTP domain name** and **password** (if set)
- **Configuration revision number:** the switch with the **highest revision** wins
- **VTP versions:** v1, v2, **v3** (v3 supports extended VLANs, a primary server, MST, and protects the database)
- Only runs on **trunk** ports

### The VTP revision number danger
A switch with a **higher revision number** but an **empty or old VLAN database** (a lab switch that is plugged into production) will **overwrite the whole VLAN database** and can take down the network.

**Prevention**
- Reset the revision number before connecting: change the domain name or set mode **transparent** and back
- Use **VTP v3** with a password, or **transparent/off** mode everywhere (very common in modern designs, since VLANs are typically automated or created manually)

```
vtp mode server
vtp domain CHETAN
vtp password Cisco123
vtp version 2
show vtp status
```

### VTP pruning
Stops flooding of broadcast/unknown unicast for VLANs on trunks to switches that have **no ports in that VLAN**. Enable on the server: `vtp pruning`.

---

## 6. Inter-VLAN routing

Three methods to route between VLANs:

| Method | Description | Use |
|---|---|---|
| **Legacy** | One physical router interface per VLAN | Obsolete (not scalable) |
| **Router on a stick (ROAS)** | One router interface, one trunk, **sub-interfaces** per VLAN | Small networks, labs |
| **SVI on an L3 switch** | Switch Virtual Interface per VLAN, switch routes in hardware | **Standard in campus networks** |
| **Routed port** | `no switchport` + IP on the port | Point-to-point uplinks to core |

### 6.1 Router on a stick
```
! Switch: trunk toward the router
interface GigabitEthernet0/1
 switchport mode trunk

! Router
interface GigabitEthernet0/0
 no shutdown
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface GigabitEthernet0/0.99
 encapsulation dot1Q 99 native
 ip address 192.168.99.1 255.255.255.0
```
- Sub-interface number is only a label. The **`encapsulation dot1Q <vlan>`** is what matters
- The physical interface needs **no IP** but must be **up**
- Limitation: a single link is a **bottleneck**; all inter-VLAN traffic goes there and back (hence "on a stick")

### 6.2 SVI on a Layer 3 switch
```
ip routing                      ! mandatory on the L3 switch
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
```
- An **SVI is "up/up"** only when the VLAN **exists** and **at least one port in that VLAN is up** (access port up, or a trunk that allows the VLAN)
- Faster than ROAS (hardware switching with CEF/ASIC)
- Hosts use the SVI IP as the **default gateway**

### 6.3 Routed port
```
interface GigabitEthernet1/0/24
 no switchport
 ip address 10.0.0.1 255.255.255.252
```

### Management SVI on an L2 switch
```
interface vlan 99
 ip address 192.168.99.2 255.255.255.0
ip default-gateway 192.168.99.1
```

---

## 7. VLAN security: VLAN hopping

| Attack | How | Prevention |
|---|---|---|
| **Switch spoofing** | Attacker's PC pretends to be a switch and negotiates a trunk via DTP, gaining access to all VLANs | `switchport mode access` + `switchport nonegotiate` on all user ports, shut unused ports |
| **Double tagging** | Attacker on the **native VLAN** sends a frame with two tags. The first switch strips the outer (native) tag and the second delivers the inner tag to the victim's VLAN (one-way only) | Change the native VLAN to an **unused** VLAN, never put users in the native VLAN, tag the native VLAN (`vlan dot1q tag native`) |

---

## Key commands

```
show vlan brief                         ! VLANs and ports (trunks are NOT listed here)
show vlan id 10
show interfaces trunk                   ! trunk ports, native VLAN, allowed, active in STP
show interfaces g0/1 switchport         ! admin/operational mode, native, access VLAN
show interfaces status
show dtp interface g0/1
show vtp status
show mac address-table
show mac address-table vlan 10
show ip interface brief                 ! SVI/sub-interface states
show running-config interface g0/1
show cdp neighbors detail               ! native VLAN mismatch hints
show spanning-tree vlan 10
```

### Troubleshooting checklist
1. **Port in the wrong VLAN?** `show vlan brief`, `show interfaces switchport`
2. **VLAN doesn't exist?** Port shows as inactive; create the VLAN
3. **Trunk not up?** DTP mismatch (auto/auto, access/trunk), `show interfaces trunk`
4. **VLAN not allowed on the trunk** (the allowed list was overwritten) or **not in the "active/forwarding" list**
5. **Native VLAN mismatch** (log message `%CDP-4-NATIVE_VLAN_MISMATCH`, STP errors, traffic leaks)
6. **Wrong default gateway** or wrong subnet mask on hosts
7. **SVI down** (no active port in the VLAN, or VLAN shutdown)
8. **`ip routing` missing** on the L3 switch
9. **VTP:** wrong domain/password/mode, a client can't create VLANs, revision number problems
10. **Encapsulation mismatch** (ISL vs 802.1Q) or a router sub-interface with the wrong VLAN ID
11. **Port security/err-disable** (`show interfaces status err-disabled`)
12. **STP blocking** the port (see the STP notes)

---

## Labs

All labs work in **Packet Tracer**, **CML** or **EVE-NG**.

### Lab 1: VLANs and trunking between two switches

**Topology**

<img width="1568" height="448" alt="lab1-topology" src="https://github.com/user-attachments/assets/142b22c4-1ad2-470a-b2ee-2a56cdc4997e" />


| Device | Port | VLAN / IP |
|---|---|---|
| PC1 | SW1 Fa0/1 | VLAN 10, 192.168.10.11/24 |
| PC2 | SW1 Fa0/2 | VLAN 20, 192.168.20.11/24 |
| PC3 | SW2 Fa0/1 | VLAN 10, 192.168.10.12/24 |
| PC4 | SW2 Fa0/2 | VLAN 20, 192.168.20.12/24 |
| SW1 – SW2 | Gi0/1 – Gi0/1 | 802.1Q trunk, VLANs 10 and 20 |

**Config (both switches)**
```
vlan 10
 name SALES
vlan 20
 name ENGINEERING
interface range fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface g0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate
```
On SW2 use the same VLAN configuration. Also create VLAN 99 on both.

**Verify**
- `show vlan brief`: Fa0/1 in VLAN 10, Fa0/2 in VLAN 20 (Gi0/1 doesn't appear as it is a trunk)
- `show interfaces trunk`: Gi0/1 trunking, native 99, VLANs 10,20,99 allowed and forwarding
- PC1 ↔ PC3 ping works (same VLAN); PC1 ↔ PC2 fails (no router)

**Experiments**
- Remove VLAN 20 from the allowed list and see PC2 ↔ PC4 fail
- Use `switchport trunk allowed vlan 10` (without `add`) and note what happens to VLAN 20
- Put both sides on `dynamic auto` and check that the link is **access**

### Lab 2: Router on a stick

**Topology**

<img width="1568" height="606" alt="lab2-topology" src="https://github.com/user-attachments/assets/207e96b6-cf44-436a-8bc5-6eeb86bdb4e6" />


| Device | Interface | IP address |
|---|---|---|
| R1 | Gi0/0.10 (VLAN 10) | 192.168.10.1/24 |
| R1 | Gi0/0.20 (VLAN 20) | 192.168.20.1/24 |
| PC1 | VLAN 10 | 192.168.10.11/24, GW 192.168.10.1 |
| PC2 | VLAN 20 | 192.168.20.11/24, GW 192.168.20.1 |

**Config**
```
! SW1
vlan 10
vlan 20
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface g0/1
 switchport mode trunk

! R1
interface g0/0
 no shutdown
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

**Verify**
- `show ip route` on R1: both subnets connected (C and L)
- PC1 pings PC2 successfully; `tracert` shows 192.168.10.1 as the first hop
- `show interfaces trunk` on SW1

**Experiments**
- Change a sub-interface to `encapsulation dot1Q 30` and see what breaks
- Use `debug ip packet` (briefly) or a packet capture to see the 802.1Q tag on the trunk
- Add a native VLAN sub-interface (`encapsulation dot1Q 99 native`)

### Lab 3: Inter-VLAN routing with an L3 switch (SVI)

**Topology**

<img width="1568" height="768" alt="lab3-topology" src="https://github.com/user-attachments/assets/aa7075fe-7f7e-42f7-b660-f0a14a6ae474" />


| VLAN | Name | SVI on L3-SW | Hosts |
|---|---|---|---|
| 10 | SALES | 192.168.10.1/24 | PC1 192.168.10.11 |
| 20 | ENGINEERING | 192.168.20.1/24 | PC2 192.168.20.11 |
| 30 | SERVERS | 192.168.30.1/24 | PC3 192.168.30.11 |

**Config**
```
! L3-SW
ip routing
vlan 10,20,30
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
interface vlan 30
 ip address 192.168.30.1 255.255.255.0
interface g0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk

! ACC-SW
vlan 10,20,30
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface fa0/3
 switchport mode access
 switchport access vlan 30
interface g0/1
 switchport mode trunk
```

**Verify**
- `show ip interface brief` on L3-SW: Vlan10, Vlan20, Vlan30 up/up
- All PCs can ping each other
- `show ip route` shows three connected subnets

**Experiments**
- Remove `ip routing` and see inter-VLAN traffic stop
- Shut down all ports in VLAN 30 and watch the **SVI go down**
- Add an ACL on `interface vlan 30` that allows only PC1 to reach the servers (`ip access-group SERVERS out`)
- Convert the uplink to a **routed port** and connect a router for internet (default route)

### Lab 4: Troubleshooting trunk and VLAN problems

**Topology**

<img width="1568" height="170" alt="lab4-topology" src="https://github.com/user-attachments/assets/ead2c042-d2fa-48f2-9be5-a0322cc4623a" />


**Setup**
1. Configure SW1 with native VLAN 99 and SW2 with native VLAN 1 (the default)
2. Allow VLAN 10 on SW1's trunk, but only `allowed vlan 20` on SW2's trunk
3. Put PC1 and PC2 in VLAN 10 with an IP on the same subnet

**Find and fix**
| Symptom | Where to look | Fix |
|---|---|---|
| Console log `%CDP-4-NATIVE_VLAN_MISMATCH` | `show interfaces trunk` on both sides | Make the native VLAN the same on both ends |
| PC1 can't ping PC2 | `show interfaces trunk`, the "allowed" and "active in management domain" columns | `switchport trunk allowed vlan add 10` |
| Port shows as `inactive` in `show vlan brief` | VLAN doesn't exist | Create the VLAN |
| Link is access when a trunk was expected | `show interfaces g0/1 switchport` (administrative vs operational mode) | Fix the DTP mode (auto/auto) or hard-code the trunk |
| Wrong VLAN | `show interfaces fa0/1 switchport` | Correct the access VLAN |

**Bonus (VTP)**
- Configure SW1 as VTP server, SW2 as client, same domain and password
- Create VLAN 40 on SW1 and watch it appear on SW2 (`show vlan brief`)
- Try to create a VLAN on the client (it fails)
- Raise the revision number on a switch and see what happens when it joins
- Change SW2 to transparent mode and see that it stops learning VLANs

---

## Interview questions

### VLAN basics

1. **What is a VLAN?**
   A logical broadcast domain created on a switch. It separates devices into groups regardless of physical location.

2. **Why do we use VLANs?**
   Smaller broadcast domains, security and segmentation, flexible design, easier policy.

3. **How many VLANs are possible? What are the VLAN ranges?**
   1 to 4094 (12-bit ID). Normal range 1 to 1005, extended 1006 to 4094.

4. **Which VLANs can't be deleted?**
   VLAN 1 and 1002 to 1005.

5. **What is the default VLAN?**
   VLAN 1. All ports are in it by default. Best practice is not to use it for users or management.

6. **Difference between a collision domain and a broadcast domain?**
   Each switch port is a collision domain. A VLAN (or a router interface) is a broadcast domain.

7. **What is a voice VLAN?**
   A VLAN for IP phone traffic, separate from the data VLAN on the same port, allowing QoS and security. The phone sends tagged frames; the PC behind it is untagged.

8. **What is a black hole VLAN?**
   An unused VLAN where unused ports are placed (and shut down) to prevent unauthorized access.

9. **What is a management VLAN?**
   The VLAN where the switch's management SVI lives (for SSH/SNMP), kept separate from users.

10. **Where are VLAN definitions stored?**
    Normal-range VLANs in `vlan.dat` in flash (not in the running config). Extended VLANs in the running config in transparent mode.

### Trunking and DTP

11. **What is a trunk?**
    A link carrying multiple VLANs between switches or to a router/firewall using tagging (802.1Q).

12. **What is 802.1Q? How big is the tag?**
    The IEEE standard for VLAN tagging. A 4-byte tag with a 12-bit VLAN ID (and 3-bit priority).

13. **What is the native VLAN?**
    The VLAN whose frames are sent untagged on a trunk (default VLAN 1). Must match on both ends.

14. **What happens if the native VLAN does not match?**
    CDP reports a mismatch, STP may complain, and traffic can leak between VLANs.

15. **ISL vs 802.1Q?**
    ISL is Cisco proprietary and encapsulates the whole frame (30 bytes); 802.1Q is the standard and inserts a 4-byte tag. ISL is deprecated.

16. **What is DTP?**
    Cisco's protocol that negotiates trunking with modes auto, desirable, trunk and access.

17. **What happens with auto/auto?**
    The link stays access because neither side initiates.

18. **Which DTP combinations form a trunk?**
    Desirable with auto/desirable/trunk; trunk with auto/desirable/trunk; auto with desirable or trunk.

19. **How do you disable DTP?**
    `switchport nonegotiate` (with mode trunk or access).

20. **Why isn't a trunk port shown in `show vlan brief`?**
    That command lists only access ports. Use `show interfaces trunk` for trunks.

21. **What does the allowed VLAN list do? What is the common mistake?**
    It limits VLANs on a trunk. The mistake is `allowed vlan 20` (without `add`), which replaces the entire list and drops other VLANs.

### VTP

22. **What is VTP and what does it synchronize?**
    A Cisco protocol that distributes VLAN IDs and names across switches in a domain. It does not assign ports.

23. **VTP modes?**
    Server (create/edit, advertises), client (receives only), transparent (local only, forwards), off.

24. **What is the VTP revision number?**
    A counter incremented with each change. The highest revision wins.

25. **What is the danger of VTP?**
    A switch with a higher revision and an empty/old database can wipe VLANs across the domain. Reset the revision before connecting, or use v3, transparent or off.

26. **What is VTP pruning?**
    Prevents flooding of a VLAN's traffic over trunks to switches that don't need it.

27. **What's new in VTP v3?**
    Support for extended VLANs, a primary server (only one can edit), MST database, better security.

### Inter-VLAN routing

28. **How do you route between VLANs?**
    Router on a stick, SVIs on an L3 switch, or routed ports/legacy separate interfaces.

29. **What is router on a stick?**
    A router connected by one trunk, with a sub-interface per VLAN (`encapsulation dot1Q`), acting as the gateway.

30. **Why is ROAS a bottleneck?**
    All inter-VLAN traffic goes up and down the same single link.

31. **What is an SVI?**
    A virtual Layer 3 interface for a VLAN (`interface vlan 10`), used as the gateway.

32. **When is an SVI up/up?**
    The VLAN exists and at least one active port (access or trunk) in that VLAN is up.

33. **What is needed on a switch to route?**
    `ip routing` (and SVIs or routed ports with IP addresses).

34. **SVI vs routed port?**
    An SVI is for a VLAN (many ports); a routed port (`no switchport`) is a single L3 interface, usually for point-to-point uplinks.

35. **Does the sub-interface number need to match the VLAN?**
    No. It is only a label. The `encapsulation dot1Q` value is what matters (matching is best practice).

### Security and scenarios

36. **What is VLAN hopping?**
    An attack to reach other VLANs through switch spoofing (DTP) or double tagging.

37. **How does double tagging work and how is it prevented?**
    The attacker in the native VLAN adds two tags; the first switch removes the outer one and forwards the inner tag to another VLAN. Prevent it with an unused native VLAN, no users in the native VLAN and tagging the native VLAN.

38. **How do you secure unused ports?**
    Shut them down, put them in a black hole VLAN, set them as access, and disable DTP.

39. **Two PCs in the same VLAN on different switches can't ping. What do you check?**
    Trunk state, VLAN allowed on the trunk, VLAN exists on both switches, native VLAN, port VLAN assignment, STP blocking, IP and mask.

40. **PCs in different VLANs can't communicate. What do you check?**
    The gateway on hosts, SVI up/up, `ip routing`, the trunk to the router, sub-interface encapsulation, ACLs, and routes.

41. **A new switch is plugged in and all VLANs disappear. What happened?**
    Probably VTP: the new switch had a higher revision number. Restore the VLAN database and switch to transparent mode or VTP v3.

42. **How do you migrate the native VLAN from 1 to 99 without an outage?**
    Create VLAN 99 on all switches and change both ends of each trunk together (within a maintenance window), because a mismatch causes leaks and STP issues.

---

## My notes

Chetan Amminabhavi
