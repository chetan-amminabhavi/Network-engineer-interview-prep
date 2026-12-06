# IS-IS (Intermediate System to Intermediate System)

## Concepts checklist

- [ ] IS-IS basics: CLNS, NET address, system ID
- [ ] Levels: Level-1, Level-2, Level-1-2 and the area design
- [ ] PDU types: Hello, LSP, CSNP, PSNP
- [ ] Adjacency formation and troubleshooting
- [ ] DIS election and pseudonode
- [ ] Metrics: narrow vs wide
- [ ] ATT bit, default routes and route leaking
- [ ] Authentication, overload bit, timers
- [ ] IS-IS vs OSPF
- [ ] Labs 1 to 4 completed

---

## 1. Overview

| Item | Value |
|---|---|
| Type | Link-state, Interior Gateway Protocol |
| Standards | ISO 10589 (original), **RFC 1195** (Integrated IS-IS for IP) |
| Algorithm | Dijkstra SPF |
| Transport | Runs **directly on Layer 2** (CLNS), **not on IP**. PDUs are carried in Layer 2 frames |
| Administrative distance | **115** |
| Metric | Default **10 per interface** (not bandwidth-based). Narrow (max 63 per link) or wide (max 16,777,215 per link) |
| Addressing | **NET** (Network Entity Title), an NSAP address, on each router |
| Hierarchy | **Level-1** (inside an area) and **Level-2** (backbone between areas) |
| Hello / Hold | **10 s / 30 s** (hold = 3 × hello) |
| Used by | Service provider backbones, large networks, data center fabrics |
| Extensibility | **TLVs**: carries IPv4, IPv6, traffic engineering, Segment Routing |

**Why service providers like IS-IS:** it doesn't depend on IP to form adjacencies (more stable), has a simple structure with few packet types, scales very well, and new features are added just by defining new TLVs.

---

## 2. IS-IS vs OSPF

| Feature | IS-IS | OSPF |
|---|---|---|
| Runs over | **Layer 2** (CLNS) | **IP** (protocol 89) |
| Area boundary | **On the link** (a router belongs to one area) | **On the router** (ABR is in multiple areas) |
| Backbone | Contiguous chain of **Level-2** routers (no "Area 0") | Area 0 required |
| Area design | Areas can be any ID; backbone doesn't need a special area | All areas must touch Area 0 |
| Router roles | L1, L2, L1/L2 | Internal, ABR, ASBR, backbone |
| Designated router | **DIS**, no backup, **preemptive** | DR + BDR, **non-preemptive** |
| Packet types | Hello, LSP, CSNP, PSNP | Hello, DBD, LSR, LSU, LSAck |
| Default metric | **10 per link** | Based on bandwidth (100 Mbps reference) |
| Extensibility | Easy: new TLVs | Needs new LSA types |
| AD | **115** | 110 |
| Neighbor MTU mismatch | **Blocks adjacency** (hellos are padded to full MTU) | Stuck in ExStart |
| Common use | ISPs, large backbones | Enterprises |

---

## 3. NET address (NSAP)

Every IS-IS router needs one NET. It is how the router is identified and which area it is in.

```
49.0001.0000.0000.0001.00
|  |    |              |
|  |    |              +-- SEL (N-selector) = 00 (always 00 for a router)
|  |    +---- System ID (6 bytes, unique per router) = 0000.0000.0001
|  +--------- Area ID = 0001
+------------ AFI = 49 (private address space)
```

| Part | Length | Notes |
|---|---|---|
| AFI | 1 byte | `49` = private (like RFC 1918) |
| Area ID | 1 to 13 bytes | Everything between AFI and System ID. Full area is `49.0001` |
| **System ID** | **6 bytes** (fixed on Cisco) | Must be **unique** in the domain |
| SEL | 1 byte | **00** for a router |

**Tip:** derive the system ID from the loopback IP. For `192.168.1.1`, pad each octet to 3 digits (`192.168.001.001`) and regroup: `1921.6800.1001`. For `1.1.1.1` this gives `0010.0100.1001`.

A router can have more than one NET (same system ID, different area IDs). This is used during area migrations.

---

## 4. Router types and levels

| Type | Role | Adjacencies | Database |
|---|---|---|---|
| **Level-1 (L1)** | Routes inside its own area | L1 neighbors in the **same area** | L1 database only |
| **Level-2 (L2)** | Routes between areas (backbone) | L2 neighbors, areas can differ | L2 database only |
| **Level-1-2 (L1/L2)** | Border: connects L1 area to backbone | L1 and L2 | **Both** databases |

- **Cisco default is `level-1-2`** for every router (change with `is-type`)
- L1 routers only know their own area. They find other areas by following a **default route** toward the closest L1/L2 router (set by the **ATT bit**)
- L1/L2 routers advertise their area's prefixes **up** into Level-2 automatically
- Level-2 routers don't send other areas' prefixes down into Level-1 by default (only the default route via ATT). **Route leaking** can do this on purpose (see section 9)
- If two L1/L2 routers in the **same area** are connected, they form **both** an L1 and an L2 adjacency

**Interface circuit types:** `isis circuit-type level-1 | level-1-2 | level-2-only` controls which adjacency types form on a link.

**Adjacency rules**

| Pair | Adjacency |
|---|---|
| L1 ↔ L1 | **Same area ID required** |
| L2 ↔ L2 | Different areas are fine |
| L1/L2 ↔ L1/L2, same area | L1 **and** L2 |
| L1/L2 ↔ L1/L2, different area | **L2 only** |
| L1 ↔ L2 | **No adjacency** |

---

## 5. PDU types

| PDU | Purpose |
|---|---|
| **IIH** (IS-IS Hello) | Find neighbors, keep adjacencies. Separate LAN L1, LAN L2 and point-to-point hellos |
| **LSP** (Link-State PDU) | Carries topology and prefix information. Separate L1 LSP and L2 LSP |
| **CSNP** (Complete Sequence Number PDU) | Summary of the **whole** LSP database. Sent by the DIS every 10 s on LANs, or once at start on point-to-point links |
| **PSNP** (Partial Sequence Number PDU) | **Acknowledges** LSPs (point-to-point) or **requests** missing LSPs |

**Layer 2 multicast addresses:** `0180.C200.0014` (all L1 ISs), `0180.C200.0015` (all L2 ISs), `0900.2B00.0005` (all ISs).

**LSP details:** each LSP has an ID (system ID + pseudonode ID + fragment number, e.g. `R1.00-00`), a sequence number and a remaining lifetime. Default **max lifetime 1200 s (20 min)**, refreshed every **900 s (15 min)**.

**Hello padding:** IS-IS pads Hellos up to the interface MTU. This detects MTU mismatches, but it means a **mismatched MTU stops the adjacency** from forming. (Disable with `no isis hello padding` if needed.)

---

## 6. Adjacency formation

**Point-to-point:** 3-way handshake (Down → Initializing → Up).
**Broadcast (LAN):** neighbors are seen in each other's Hellos. No 3-way handshake.

**Adjacency not forming checklist**
1. Layer 2 up and both interfaces have `ip router isis`
2. **L1 neighbors: same area ID** in the NET
3. **Duplicate system ID** on both routers
4. Mismatched **circuit-type** or **is-type** (L1-only to L2-only never forms)
5. **MTU mismatch** (Hello padding)
6. **Authentication** mismatch
7. On **LAN interfaces**, both interfaces must be in the **same IP subnet** (point-to-point links don't check this)
8. Interface is **passive** (passive interfaces don't send hellos)
9. L2 frames being blocked (filters/ACLs at layer 2)
10. `metric-style` mismatch causes **missing routes**, not a failed adjacency

---

## 7. DIS (Designated Intermediate System)

On **broadcast** networks, one router is elected DIS (similar to OSPF's DR):

| Property | DIS |
|---|---|
| Election | Highest **interface priority** (default **64**, range 0–127), then highest **SNPA (MAC address)** |
| **Preemptive** | **Yes**: a router with a higher priority takes over immediately |
| Backup | **None** (no BDR) |
| Per level | A separate DIS for Level-1 and for Level-2 |
| Function | Creates the **pseudonode** LSP representing the LAN and sends CSNPs every 10 s |
| Hello interval | DIS sends hellos every **3.33 s** (faster) |
| Priority 0 | Does **not** make a router ineligible (unlike OSPF), it just lowers its preference |

Everyone on the LAN forms adjacencies with **all** neighbors (not only the DIS), unlike OSPF.

Change priority: `isis priority 100` on the interface.
Remove DIS completely: `isis network point-to-point` on a link with only two routers.

---

## 8. Metrics

| Style | Per link | Per path | Notes |
|---|---|---|---|
| **Narrow** (old) | 1 – 63 | 1023 max | 6-bit. Supports only a small range |
| **Wide** | 1 – 16,777,215 | 4,261,412,864 | 24-bit link, 32-bit path. Needed for traffic engineering, IPv6 and fine-grained control |

- Default metric on Cisco is **10 for every interface**, regardless of its bandwidth
- Set it per interface: `isis metric 40`
- Switch to wide on **all routers**: `metric-style wide`
- **Both ends must use a compatible metric style**, or routes won't be seen correctly. (`metric-style transition` accepts both, use it only while migrating)
- Path cost = sum of outgoing link metrics along the path + the prefix metric (a loopback's default is 10)

---

## 9. ATT bit, default routes and route leaking

### ATT (Attached) bit
An L1/L2 router sets the **ATT bit** in its Level-1 LSP when it has a Level-2 adjacency to **another area**. L1 routers see the bit and install a **default route** (`i*L1 0.0.0.0/0`) toward the **nearest** L1/L2 router (lowest metric).

Result: L1 routers don't need to know all the other areas, they simply follow the default.

### Route leaking (L2 → L1)
Because L1 routers only have a default route, they might choose a suboptimal exit when there are several L1/L2 routers. **Leaking** selected Level-2 prefixes into Level-1 gives them specific routes:

```
router isis
 redistribute isis ip level-2 into level-1 distribute-list 100
!
access-list 100 permit ip any any
```
Leaked routes show as `i ia` (inter-area) in the routing table. Use an ACL or prefix list to leak only what is needed.

### Other options
- **Default route origination:** `default-information originate` (a router with a default route advertises it into IS-IS)
- **Summarization:** `summary-address 192.168.0.0 255.255.252.0 level-2`
- **Overload bit:** `set-overload-bit` (or `set-overload-bit on-startup 180`) tells others not to route *through* this router. Used during maintenance or while BGP converges

---

## 10. Route types in the routing table

| Code | Meaning |
|---|---|
| `i L1` | Level-1 route (inside the area) |
| `i L2` | Level-2 route (other areas) |
| `i ia` | Inter-area route leaked from L2 into L1 |
| `i*L1` | Level-1 **default route** from the ATT bit |

Route preference order: **L1 intra-area > L2 > external**. IS-IS AD is **115** for all.

---

## 11. Authentication

Two separate places:

```
! 1. Hello authentication (per interface): protects adjacency formation
key chain ISIS-KEY
 key 1
  key-string MyStr0ngKey
interface g0/0
 isis authentication mode md5
 isis authentication key-chain ISIS-KEY

! 2. LSP/SNP authentication (per router, per level): protects the database
router isis
 authentication mode md5 level-1
 authentication key-chain ISIS-KEY level-1
 authentication mode md5 level-2
 authentication key-chain ISIS-KEY level-2
```
Interface authentication protects **Hellos**; router-level authentication protects **LSPs and SNPs**. Configure both for full protection.

---

## 12. IPv6 with IS-IS

IS-IS carries IPv6 prefixes in a new TLV, so there's **one protocol and one adjacency** for both IPv4 and IPv6 (single topology by default).

```
interface g0/0
 ipv6 address 2001:db8:12::1/64
 ipv6 router isis
router isis
 address-family ipv6
  multi-topology        ! optional: separate IPv6 topology
```
With single topology, **all IS-IS interfaces must support both IPv4 and IPv6** or routes can blackhole. Use multi-topology if only some links do.

---

## Key commands

### Basic configuration

```
router isis
 net 49.0001.0000.0000.0001.00
 is-type level-1-2                 ! default on Cisco: level-1, level-1-2 or level-2-only
 metric-style wide
 passive-interface Loopback0
!
interface g0/0
 ip address 10.0.12.1 255.255.255.252
 ip router isis                    ! enables IS-IS on the interface
 isis network point-to-point       ! no DIS on 2-router links
 isis circuit-type level-1         ! optional: restrict adjacency types
 isis metric 20                    ! optional
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 ip router isis
```

### Verification

```
show isis neighbors                  ! neighbors, level, state, hold time (shows hostnames)
show clns neighbors                  ! same data from the CLNS view
show isis database                   ! LSPs for L1 and L2
show isis database detail            ! prefixes and metrics inside the LSPs
show isis topology                   ! SPF results per router
show isis hostname                   ! system ID to hostname mapping
show isis interface                  ! per-interface status
show clns interface g0/0             ! circuit type, DIS, priority, metric
show ip protocols                    ! IS-IS summary, metric style
show ip route isis                   ! IS-IS routes only (i L1, i L2, i ia)
show isis rib                        ! IS-IS RIB
```

### Troubleshooting

```
debug isis adj-packets               ! hellos and adjacency problems
debug isis update-packets            ! LSPs, CSNP, PSNP
debug isis spf-events                ! SPF runs
clear isis *                         ! reset IS-IS (disruptive)
```

---

## Troubleshooting checklist

**Missing routes with a working adjacency**
1. `metric-style` mismatch (narrow vs wide) between neighbors
2. Interface missing `ip router isis`
3. L1 router needs the **ATT bit** from an L1/L2 neighbor in another area: check `show isis database detail` for ATT
4. Leaking or summarization is hiding it
5. A different protocol with lower AD wins (EIGRP 90, OSPF 110, static 1)
6. Single-topology IPv6 on links without IPv6

**Slow or odd convergence**
1. Check LSP lifetime and `show isis database` for flapping LSPs (sequence numbers increasing fast)
2. `isis network point-to-point` on two-router links removes DIS delays
3. Tune `spf-interval` and `prc-interval`, use BFD (`isis bfd`)

---

## Labs

All labs work in **CML**, **EVE-NG** or **Packet Tracer** (IS-IS support varies in Packet Tracer; CML or EVE-NG is best).

### Lab 1: Basic IS-IS, single area

**Topology**

<img width="700" height="1286" alt="lab1-topology" src="https://github.com/user-attachments/assets/020cc44a-d6dd-40e6-93df-85d94f5ec1d3" />


| Device | Interface | IP address | NET |
|---|---|---|---|
| R1 | g0/0, Lo0 | 10.0.12.1/30, 1.1.1.1/32 | 49.0001.0000.0000.0001.00 |
| R2 | g0/0, g0/1, Lo0 | 10.0.12.2/30, 10.0.23.1/30, 2.2.2.2/32 | 49.0001.0000.0000.0002.00 |
| R3 | g0/0, Lo0 | 10.0.23.2/30, 3.3.3.3/32 | 49.0001.0000.0000.0003.00 |

**Config (R1; repeat on R2 and R3 with their own NET and interfaces)**
```
router isis
 net 49.0001.0000.0000.0001.00
 metric-style wide
 passive-interface Loopback0
interface g0/0
 ip router isis
 isis network point-to-point
interface Loopback0
 ip router isis
```

**Verify**
- `show isis neighbors` on R2 lists R1 and R3. Note the **Type** (L1 / L2 / L1L2): since all are L1/L2 in one area, there are **both** an L1 and an L2 adjacency
- `show ip route isis` on R1 shows `i L1 3.3.3.3/32`
- `show isis database` shows the LSPs `R1.00-00`, `R2.00-00`, `R3.00-00` (hostnames from dynamic hostname mapping)
- Ping `3.3.3.3` from R1's loopback

**Break and fix**
- Change R3's NET area to `49.0002`. The L1 adjacency to R2 drops, the L2 adjacency stays. Fix it
- Duplicate system ID on R1 and R3: observe the problem and fix it
- Change one router's MTU: the adjacency drops (Hello padding)

### Lab 2: Multi-area design with L1, L1/L2 and the ATT bit

**Topology**

<img width="1568" height="238" alt="lab2-topology" src="https://github.com/user-attachments/assets/1ba5af86-5092-4eb2-ac86-d1f327fa7f95" />


| Link | Subnet | Addresses |
|---|---|---|
| R1 – R2 | 10.0.12.0/30 | R1 .1, R2 .2 (Level-1) |
| R2 – R3 | 10.0.23.0/30 | R2 .1, R3 .2 (Level-2 only) |
| R3 – R4 | 10.0.34.0/30 | R3 .1, R4 .2 (Level-1) |
| NETs | | R1 49.0001.0000.0000.0001.00, R2 49.0001.0000.0000.0002.00, R3 49.0002.0000.0000.0003.00, R4 49.0002.0000.0000.0004.00 |

**Config highlights**
```
! R1 and R4: Level-1 only
router isis
 is-type level-1

! R2: L1/L2 (default). Link to R1 = L1, link to R3 = L2
interface g0/0              ! to R1
 isis circuit-type level-1
interface g0/1              ! to R3
 isis circuit-type level-2-only

! R3: L1/L2. Link to R2 = L2, link to R4 = L1
interface g0/0              ! to R2
 isis circuit-type level-2-only
interface g0/1              ! to R4
 isis circuit-type level-1
```
Enable `ip router isis` and `metric-style wide` everywhere, as in Lab 1.

**Verify**
- R1: `show ip route isis` shows `i*L1 0.0.0.0/0` via R2 (the **ATT bit**) and **no** routes for 3.3.3.3 and 4.4.4.4
- R2: `show ip route isis` shows `i L1 1.1.1.1/32` and `i L2 3.3.3.3/32`, `i L2 4.4.4.4/32`
- R2: `show isis neighbors` shows R1 as L1 and R3 as L2
- Ping `4.4.4.4` from R1's loopback: works through the default route and L2 backbone
- `show isis database detail` on R1: look for **ATT** in R2's LSP

**Route leaking**
```
! On R2 (L1/L2)
router isis
 redistribute isis ip level-2 into level-1 distribute-list 100
access-list 100 permit ip any any
```
- R1 now shows `i ia 3.3.3.3/32` and `i ia 4.4.4.4/32`, in addition to the default

**Learn:** L1 vs L2 behavior, the area boundary on the **link**, the ATT bit, and route leaking.

### Lab 3: DIS election on a LAN

**Topology**

<img width="1284" height="492" alt="lab3-topology" src="https://github.com/user-attachments/assets/2fc04bdb-831d-4b9b-a595-4533e582ce5d" />


| Device | Interface | IP address |
|---|---|---|
| R1 | g0/0 | 10.0.100.1/24 |
| R2 | g0/0 | 10.0.100.2/24 |
| R3 | g0/0 | 10.0.100.3/24 |

All three routers are in area 49.0001 with NETs ending `...0001.00`, `...0002.00`, `...0003.00`. Do **not** set `isis network point-to-point` on these LAN interfaces.

**Steps**
1. Enable IS-IS on all three routers. Check `show clns interface g0/0` and `show isis neighbors`. All priorities are 64, so the DIS is the router with the **highest MAC address**
2. Look at the database: `show isis database` shows a **pseudonode LSP** such as `R3.01-00` created by the DIS
3. Set a higher priority on R2:
```
interface g0/0
 isis priority 100
```
4. R2 becomes DIS **immediately** (preemptive). Compare this with OSPF, where the DR would not change
5. Set `isis priority 127` on R3 and watch it take over
6. Remove the DIS: put `isis network point-to-point` on a **two-router** link and compare the database (no pseudonode LSP)

**Learn:** preemptive DIS election, pseudonodes, no backup DIS, and that all routers on the LAN are adjacent with each other.

### Lab 4: Metrics, wide style, authentication and overload bit

**Topology**

<img width="1568" height="428" alt="lab4-topology" src="https://github.com/user-attachments/assets/c266dc37-645a-4413-aae4-c3a3e27f7c3d" />


| Link | Subnet | Addresses |
|---|---|---|
| R1 – R2 | 10.0.12.0/30 | R1 .1, R2 .2 |
| R2 – R3 | 10.0.23.0/30 | R2 .1, R3 .2 |
| R1 – R3 (direct) | 10.0.13.0/30 | R1 .1, R3 .2 |
| Loopbacks | /32 | R1 1.1.1.1, R2 2.2.2.2, R3 3.3.3.3 |

**Steps**
1. Configure IS-IS in area 49.0001 on all routers (as in Lab 1) with **default** metrics
2. On R1: `show ip route 3.3.3.3`. Expected metric about **20** over the direct link (10 link + 10 loopback). The path through R2 would cost 30
3. Raise the direct link's cost on R1:
```
interface g0/2        ! the direct link to R3
 isis metric 40
```
   Now the direct path is about 50 and R1 prefers the path **through R2** (about 30). Confirm with `show ip route 3.3.3.3` and `traceroute`
4. Convert to **wide** metrics on all routers (`metric-style wide`) and use `isis metric 1000` to see values beyond the narrow limit of 63. Try setting `isis metric 100` while still on narrow style: it is rejected
5. **Authentication:** configure the interface hello authentication and router-level LSP authentication from section 11. Break the key on one router and watch the adjacency drop, then fix it
6. **Overload bit:** on R2 run `set-overload-bit`. R1 and R3 no longer route **through** R2 (traffic to R2's own loopback still works). Remove it afterwards
7. Optional: `summary-address` and `default-information originate`

**Learn:** metric manipulation, narrow vs wide limits, two kinds of authentication, and the overload bit used in maintenance.

**Bonus labs**
- IPv6 IS-IS with `ipv6 router isis` and compare single vs multi-topology
- BFD with IS-IS (`isis bfd`) and measure failover
- Add a second L1/L2 router to Lab 2 and use route leaking to choose the best exit
- Migrate an area ID by giving a router two NETs

---

## Interview questions

### Fundamentals

1. **What is IS-IS?**
   A link-state IGP (ISO 10589, adapted for IP in RFC 1195) that uses Dijkstra SPF. It runs directly over Layer 2, not IP.

2. **What is the AD of IS-IS?**
   115.

3. **Does IS-IS use TCP, UDP or IP?**
   None. It runs directly over Layer 2 using CLNS PDUs, so it doesn't depend on IP addressing to form adjacencies.

4. **What is a NET and how do you read `49.0001.0000.0000.0001.00`?**
   The router's NSAP address: AFI 49, area ID 0001, system ID 0000.0000.0001, SEL 00.

5. **What is the system ID and what are its rules?**
   A 6-byte unique router identifier. It must be unique across the IS-IS domain.

6. **What is the SEL value for a router?**
   00.

7. **What are the IS-IS PDU types?**
   Hello (IIH), LSP, CSNP and PSNP.

8. **What is the difference between CSNP and PSNP?**
   CSNP is a summary of the whole database (sent by the DIS on LANs). PSNP acknowledges LSPs or requests missing ones.

9. **What are the default Hello and Hold timers?**
   10 s and 30 s (the DIS sends hellos every 3.33 s).

### Levels and areas

10. **Explain Level-1, Level-2 and Level-1-2 routers.**
    L1 routes inside an area, L2 routes between areas, and L1/L2 does both and connects an area to the backbone. Cisco routers are L1/L2 by default.

11. **Where is the area boundary in IS-IS compared with OSPF?**
    On the **link** between routers, because each router sits entirely in one area. In OSPF, the boundary is on the ABR.

12. **Is there an "Area 0" in IS-IS?**
    No. The backbone is the contiguous set of Level-2 capable routers.

13. **What are the adjacency rules for L1 and L2?**
    L1 needs the same area ID; L2 can be across different areas; L1 to L2-only never forms.

14. **How does an L1 router reach other areas?**
    Through a default route installed because of the **ATT bit** set by the nearest L1/L2 router.

15. **When does an L1/L2 router set the ATT bit?**
    When it has a Level-2 adjacency to a router in a different area.

16. **What is route leaking and why use it?**
    Redistributing selected L2 routes into L1 so L1 routers have specific routes and can choose optimal exits.

17. **What does `i ia` mean in the routing table?**
    An inter-area route leaked from Level-2 into Level-1.

### DIS and adjacencies

18. **What is the DIS and how is it elected?**
    The LAN's designated router. Highest interface priority (default 64) wins, then highest MAC address.

19. **How does DIS differ from OSPF's DR?**
    It's preemptive, there is no backup, and all routers form adjacencies with each other.

20. **What is a pseudonode?**
    A virtual node created by the DIS to represent the LAN in the LSP database.

21. **How do you avoid DIS election on a link?**
    Configure `isis network point-to-point` on two-router links.

22. **Two routers don't form an IS-IS adjacency. What do you check?**
    Section 6 checklist: area ID (L1), duplicate system ID, circuit/is-type, MTU, authentication, subnet on LANs, passive interface, `ip router isis`.

23. **Why does an MTU mismatch break an IS-IS adjacency?**
    Hellos are padded to the interface MTU, so a smaller-MTU neighbor can't receive them.

24. **Adjacency is up but routes are missing. Likely cause?**
    A `metric-style` mismatch (narrow vs wide), missing `ip router isis` on an interface, or leaking/filtering.

### Metrics and features

25. **What is the default IS-IS metric?**
    10 per interface regardless of bandwidth.

26. **Narrow vs wide metrics?**
    Narrow: 6-bit, max 63 per link and 1023 per path. Wide: 24-bit, max 16,777,215 per link, needed for traffic engineering and fine control.

27. **What happens if one router uses narrow and the neighbor uses wide?**
    Adjacency forms but routes may not be understood correctly. Use `metric-style transition` temporarily when migrating.

28. **How is the IS-IS path cost calculated?**
    Sum of outgoing link metrics along the path plus the destination prefix's metric.

29. **What is the overload bit?**
    A flag that tells other routers not to use this router for transit traffic. Used during maintenance or startup.

30. **How do you authenticate IS-IS?**
    Hello authentication per interface (`isis authentication`) and LSP/SNP authentication under the router, per level.

31. **How does IS-IS support IPv6?**
    With new TLVs, in the same process and adjacency (single topology by default; multi-topology is optional).

32. **What is a TLV and why does it matter?**
    Type-Length-Value fields in LSPs. New features (IPv6, TE, Segment Routing) are added by defining new TLVs without changing the protocol.

### Design and scenarios

33. **Why do service providers prefer IS-IS?**
    No dependence on IP for adjacencies, simple and stable, scales well, extensible TLVs, and good support for traffic engineering and Segment Routing.

34. **IS-IS vs OSPF: when would you pick each?**
    IS-IS for large, stable backbones and SP networks; OSPF for enterprises with broader vendor/staff familiarity. Both converge quickly when tuned.

35. **Your L1 router has only a default route and picks the wrong exit. Fix?**
    Leak specific L2 prefixes into L1 on the L1/L2 routers so the L1 router can choose the best path.

36. **How would you design IS-IS for a large network?**
    A Level-2 backbone with L1 areas per region/site, L1/L2 routers at area borders, wide metrics, point-to-point links, summarization at L1/L2, authentication, and BFD.

37. **How do you take a router out of the transit path for maintenance?**
    Set the overload bit, check that traffic moves, do the work, then clear it.

38. **How would you migrate an IS-IS router from area 49.0001 to 49.0002 with minimal disruption?**
    Add the new NET alongside the old one (same system ID), move adjacencies, then remove the old NET.

39. **Two routers on the same LAN keep flipping the DIS role. Why?**
    Priority and MAC changes, or a flapping interface. Because election is preemptive, any change causes immediate reelection, and each change regenerates the pseudonode LSP. Set explicit priorities and use point-to-point where possible.

40. **IS-IS database shows LSP sequence numbers increasing rapidly. What does it mean?**
    An LSP is being regenerated constantly: a flapping interface or route. Find the originating router with `show isis database` and check its links.

---

## My notes

Chetan Amminabhavi
