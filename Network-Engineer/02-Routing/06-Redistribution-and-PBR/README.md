# Route Redistribution and Policy-Based Routing (PBR)

## Concepts checklist

- [ ] What redistribution is and when it is needed
- [ ] Seed metric and defaults for each protocol
- [ ] Redistribution into OSPF, EIGRP, RIP, IS-IS and BGP
- [ ] Route-maps, prefix-lists and route tags
- [ ] Problems: loops, suboptimal routing, route feedback
- [ ] Loop prevention with tags and AD
- [ ] PBR: how it works, match and set commands
- [ ] PBR with tracking and local PBR
- [ ] PBR vs normal routing
- [ ] Labs 1 to 4 completed

---

# Part 1: Route Redistribution

## 1. What is redistribution?

Redistribution takes routes learned from **one routing source** and advertises them into **another routing protocol**. Routing protocols don't share routes with each other automatically.

**When it is needed**
- Merging networks (company mergers) that run different protocols
- Migrating from one protocol to another (for example EIGRP to OSPF)
- Connecting to a partner or an ISP
- Advertising **static** or **connected** routes into a dynamic protocol
- Different parts of the network use different vendors/protocols

Redistribution is done on the **boundary router** (called an **ASBR** in OSPF terms) that runs **both** protocols. It is configured **under the protocol receiving the routes**.

```
router <receiving-protocol>
 redistribute <source-protocol> [process-id] [options]
```
Read it as: "into this protocol, redistribute routes from that source".

Sources can be: `connected`, `static`, `ospf <id>`, `eigrp <as>`, `rip`, `isis`, `bgp <as>`.

---

## 2. The seed metric

Different protocols use different metrics, which can't be compared, so the receiving protocol needs a **seed metric** for redistributed routes.

| Redistributing into | Seed metric | Default if not set | Route appears as |
|---|---|---|---|
| **OSPF** | Cost | **20** (BGP routes: 1) | **O E2** (AD 110) |
| **EIGRP** | Bandwidth, delay, reliability, load, MTU | **None: routes are not redistributed** (from another protocol) | **D EX** (AD 170) |
| **RIP** | Hop count | **Infinity (16)**: routes are unusable | **R** (AD 120) |
| **IS-IS** | Metric | 0 | `i L2` (AD 115) |
| **BGP** | MED = IGP metric | IGP metric | Origin **incomplete (?)** |

Set it per command (`metric ...`) or for all with `default-metric ...`.

### Examples
```
! Into OSPF
router ospf 1
 redistribute eigrp 100 subnets metric 50 metric-type 1

! Into EIGRP (bandwidth kbps, delay in 10s of µs, reliability, load, MTU)
router eigrp 100
 redistribute ospf 1 metric 100000 10 255 1 1500

! Into RIP
router rip
 redistribute ospf 1 metric 3

! Into IS-IS
router isis
 redistribute ospf 1 metric 10 level-2
```

### Important keywords
| Keyword | Meaning |
|---|---|
| **`subnets`** (OSPF) | **Required** to redistribute subnetted (classless) routes. Without it, only classful networks are redistributed |
| `metric-type 1 \| 2` (OSPF) | E1 adds the internal cost to the ASBR; E2 (default) keeps the seed metric fixed |
| `route-map NAME` | Filter or modify the routes being redistributed |
| `tag N` | Mark the routes (used for loop prevention) |

### Redistributing between two instances of the same protocol
- **EIGRP AS 100 ↔ EIGRP AS 200:** metrics are carried over automatically, routes become external (D EX, AD 170)
- **OSPF process 1 ↔ OSPF process 2:** needs `subnets`, and the routes become E2 routes

---

## 3. Administrative distance after redistribution

| Route | AD |
|---|---|
| OSPF (internal and external) | 110 |
| EIGRP **internal** | 90 |
| EIGRP **external** (redistributed) | **170** |
| RIP | 120 |
| IS-IS | 115 |
| eBGP / iBGP | 20 / 200 |

An EIGRP route that was redistributed in is an **external** route and has AD **170**, so it is trusted less than the same route learned natively.

---

## 4. Route-maps, prefix-lists and tags

### Route-map structure
```
route-map NAME {permit | deny} <sequence>
 match <condition>
 set <action>
```
- Processed in **sequence order**. The first match wins
- `permit` + match → route is allowed (and `set` actions are applied)
- `deny` + match → route is blocked
- **Implicit deny at the end:** anything not matched is dropped. Add a final `permit` with no match to allow the rest
- A route-map used in redistribution that has **no match statements** in a permit clause matches **everything**

### Common `match` and `set`
| match | set |
|---|---|
| `match ip address prefix-list NAME` | `set metric 100` |
| `match ip address 10` (ACL) | `set metric-type type-1` |
| `match tag 100` | `set tag 100` |
| `match interface g0/0` | `set local-preference` (BGP) |
| `match route-type external` | `set ip next-hop` |

### Prefix-list (preferred over ACLs for routes)
```
ip prefix-list ALLOW seq 5 permit 192.168.0.0/16 le 24
ip prefix-list ALLOW seq 10 deny 0.0.0.0/0 le 32
```

### Route tags
A **tag** is a number attached to a route that stays with it as it moves through the network (carried by OSPF E2 routes and EIGRP external routes). Used to recognize "where did this route come from?" and prevent it from being redistributed back.

---

## 5. Redistribution problems and solutions

### Problem 1: Missing seed metric
Redistributed routes don't show up (EIGRP) or are unusable (RIP). **Fix:** set `metric` or `default-metric`.

### Problem 2: Missing `subnets` in OSPF
Only classful networks are redistributed, so most subnets are missing. **Fix:** add `subnets`.

### Problem 3: Suboptimal routing
The metric is reset at the boundary, so a router may pick a worse path through another domain. **Fix:** use consistent metrics, route-maps, or change AD with the `distance` command.

### Problem 4: Routing loops and route feedback (two or more redistribution points)

With **mutual redistribution** at two boundary routers, a route can be redistributed from A into B at ASBR 1, and then back from B into A at ASBR 2. Each redistribution **changes the route's metric and AD**, so the looped copy may look **better** than the original and win, which can cause loops or sub-optimal paths.

Typical trigger: a redistributed route gets a **lower AD** than the original (for example RIP routes, AD 120, redistributed into OSPF, AD 110, where the OSPF copy beats the native RIP route on another router).

**Solutions**
| Solution | How |
|---|---|
| **Route tags** | Tag at the first redistribution, deny that tag at the second |
| **Route filtering** | Prefix-lists/route-maps so only the intended routes are redistributed |
| **Change AD** | `distance` command so redistributed routes are less preferred than native ones |
| **Single point of redistribution** | Simplest design, but no redundancy |
| **Summarization / default routes** | Reduce what needs to be exchanged |
| **Passive interfaces / distribute lists** | Stop routes being learned where they shouldn't |

### Tag-based loop prevention (the standard pattern)
Use **two route-maps** on **each** ASBR:
```
! Routes entering OSPF from EIGRP get tag 90; refuse routes that came from OSPF (tag 110)
route-map EIGRP-TO-OSPF deny 10
 match tag 110
route-map EIGRP-TO-OSPF permit 20
 set tag 90

! Routes entering EIGRP from OSPF get tag 110; refuse routes that came from EIGRP (tag 90)
route-map OSPF-TO-EIGRP deny 10
 match tag 90
route-map OSPF-TO-EIGRP permit 20
 set tag 110

router ospf 1
 redistribute eigrp 100 subnets route-map EIGRP-TO-OSPF
router eigrp 100
 redistribute ospf 1 metric 100000 10 255 1 1500 route-map OSPF-TO-EIGRP
```

Rule: **tag on the way in, deny the tag on the way back out.**

---

## 6. Other redistribution notes

| Topic | Note |
|---|---|
| `redistribute connected` | Advertises connected networks **without** enabling the protocol on that interface (useful for loopbacks or user LANs). Interface is not a neighbor, so it is safer than `network` |
| `redistribute static` | Advertises static routes (for example a default route or Null0 summary) |
| Default route | `default-information originate` (OSPF/IS-IS), or redistribute a static default |
| BGP → IGP | **iBGP routes are not redistributed into an IGP by default** (loop prevention). Use `bgp redistribute-internal` with great care. Prefer redistributing specific, filtered eBGP routes or default routes |
| IGP → BGP | Origin is "incomplete". Often better to use `network` statements or aggregates |
| Route-map on redistribution | The correct place to filter, tag and change metrics |

### Verify redistribution
```
show ip route ospf                  ! O E2 routes
show ip route eigrp                 ! D EX routes
show ip route 172.20.0.0            ! AD, metric, tag, how it was learned
show ip ospf database external      ! Type 5 LSAs and their tags
show ip eigrp topology 172.20.0.0/24 ! external route details and tag
show ip protocols                   ! redistribution summary under each protocol
show route-map                      ! route-maps and match counters
show ip prefix-list
```

### Troubleshooting checklist
1. Is the route in the **routing table** of the redistributing router, from the **source** protocol? (Only routes in the RIB are redistributed)
2. Is the **seed metric** set (EIGRP, RIP)?
3. **`subnets`** keyword on OSPF?
4. **Route-map** denying it (check the implicit deny)?
5. Does the receiving protocol accept it (distribute-list, area type: stub areas block Type 5 external)?
6. Is a **better AD** route hiding it?
7. Two-way redistribution: check tags and for loops (`traceroute`)

---

# Part 2: Policy-Based Routing (PBR)

## 7. What is PBR?

Normal routing decides by **destination address only**. **Policy-Based Routing** lets you choose the path based on **other criteria** (source address, protocol, port, packet size, and so on) and **overrides the routing table** for the traffic that matches.

**Typical uses**
- Send traffic from different **user groups** (users, guests, servers) out different ISPs
- Send certain **applications** (web, VoIP, backups) over a specific link
- Force traffic through a **firewall, IDS or proxy**
- **Mark traffic** with DSCP/precedence for QoS
- **Source-based routing** for multihomed servers

| Normal routing | PBR |
|---|---|
| Based on **destination** | Based on **source, protocol, port, size, ...** |
| Routing table decides | Route-map decides (before the routing table) |
| Applies to all traffic | Applies only to traffic **matching** the policy |

---

## 8. How PBR works

1. A packet arrives on an interface with an **`ip policy route-map`**
2. The packet is compared with the route-map **sequences in order**
3. If a **permit** sequence matches, the `set` action is applied (for example the next hop is forced)
4. If **no match** (or a `deny` sequence matches), the packet is **routed normally** using the routing table

**Key points**
- PBR is applied to traffic **entering** an interface (inbound). The route-map goes on the **ingress** interface
- `ip local policy route-map` applies PBR to **traffic generated by the router itself**
- In PBR, a **`deny`** (or no match) does not drop traffic. It means "**don't policy-route it**"
- Use an **ACL** (or `match length`) to define the traffic. `permit` in the ACL = match
- PBR is **not** automatic for return traffic: make sure the return path is also correct

### Configuration pattern
```
ip access-list extended USERS
 permit ip 192.168.10.0 0.0.0.255 any
!
route-map PBR-POLICY permit 10
 match ip address USERS
 set ip next-hop 203.0.113.1
!
interface GigabitEthernet0/1          ! ingress interface (where traffic comes from)
 ip policy route-map PBR-POLICY
```

---

## 9. Match and set commands

### match
| Command | Matches |
|---|---|
| `match ip address <acl>` | Source, destination, protocol, port (ACL based) |
| `match length 64 128` | Packet size range |
| `match ipv6 address <acl>` | IPv6 traffic |

### set (what to do)
| Command | Action |
|---|---|
| `set ip next-hop <ip> [ip2 ...]` | Forward to this next hop. With several, the first reachable one is used |
| `set ip next-hop verify-availability <ip> <seq> track <n>` | Use this next hop only while the **track object is up** |
| `set ip next-hop recursive <ip>` | Next hop is resolved through the routing table |
| `set interface <int>` | Send out this interface (point-to-point links) |
| `set ip default next-hop <ip>` | Used **only if the routing table has no specific route** (the destination is not known except by a default route) |
| `set ip dscp <value>` / `set ip precedence` | Mark the traffic for QoS |
| `set vrf <name>` | Send into a different VRF |

### `set ip next-hop` vs `set ip default next-hop`
| | Behavior |
|---|---|
| `set ip next-hop` | Policy is **always used** for matching traffic (overrides the routing table, even if a more specific route exists) |
| `set ip default next-hop` | Used **only when the routing table has no explicit route** (only a default route or nothing) for the destination. Routing table wins when it has a specific route |

### Failure behavior
If the next hop is unreachable, PBR may fall back to normal routing, but if the **link is up and the next hop device is down** (or the path beyond is broken), traffic can be **black-holed**. Use **IP SLA tracking** with `verify-availability` so the policy is used only while the next hop works.

---

## 10. PBR with tracking (failover)

```
ip sla 2
 icmp-echo 198.51.100.1 source-interface g0/3
 frequency 5
ip sla schedule 2 life forever start-time now
track 2 ip sla 2 reachability
!
route-map WEB-VIA-B permit 10
 match ip address WEB
 set ip next-hop verify-availability 198.51.100.1 10 track 2
```
If the tracked next hop goes down, the policy no longer applies and the traffic is **routed normally** through the routing table (for example the default route to the other ISP).

---

## 11. PBR vs other tools

| Need | Best tool |
|---|---|
| Route by destination | Normal routing / static routes |
| Backup path when a route disappears | Floating static route |
| Route by **source** or **application** | **PBR** |
| Influence BGP path selection | Route-maps with BGP attributes (Local Pref, MED) |
| Different routing table per customer/segment | **VRF** |
| Load balancing across paths | ECMP or PBR |

**Limits of PBR**
- Hard to manage at scale (per interface, per router)
- Can affect performance on software-switched platforms (modern routers/switches handle it in hardware but have ACL/TCAM limits)
- Doesn't react to failures without tracking
- Can create **asymmetric routing**, which breaks stateful firewalls and NAT if not planned

---

## Key commands

### PBR verification

```
show ip policy                          ! which interfaces have which route-map
show route-map                          ! match counters (shows if traffic is hitting the policy)
show route-map PBR-POLICY
show ip interface g0/1 | include policy
show access-lists USERS                 ! ACL match counters
show track                              ! tracked objects
traceroute 8.8.8.8 source 192.168.10.1  ! see which path is used
debug ip policy                         ! CAREFUL: can overload the router, use an ACL to limit it
```

---

## Labs

All labs work in **Packet Tracer**, **CML** or **EVE-NG**.

### Lab 1: Basic mutual redistribution between EIGRP and OSPF

**Topology**

<img width="1568" height="256" alt="lab1-topology" src="https://github.com/user-attachments/assets/7f5c5d47-7b09-432d-8cc4-516a22619b52" />


| Device | Interface | IP address |
|---|---|---|
| R1 | g0/0 / Lo1 | 10.0.12.1/30 / 192.168.1.1/24 |
| R2 | g0/0 / g0/1 | 10.0.12.2/30 / 10.0.23.1/30 |
| R3 | g0/0 / Lo1 | 10.0.23.2/30 / 172.20.0.1/24 |

**Config**
```
! R1: EIGRP only
router eigrp 100
 network 10.0.12.0 0.0.0.3
 network 192.168.1.0 0.0.0.255
 passive-interface Loopback1
 no auto-summary

! R3: OSPF only
router ospf 1
 network 10.0.23.0 0.0.0.3 area 0
 network 172.20.0.0 0.0.0.255 area 0

! R2 (ASBR): both protocols, redistribute both ways
router eigrp 100
 network 10.0.12.0 0.0.0.3
 redistribute ospf 1 metric 100000 10 255 1 1500
 no auto-summary
router ospf 1
 network 10.0.23.0 0.0.0.3 area 0
 redistribute eigrp 100 subnets
```
(Loopback1 on R1 must be advertised in EIGRP, and on R3 in OSPF, as shown.)

**Verify**
- Before redistribution: R1 can't see 172.20.0.0/24 and R3 can't see 192.168.1.0/24
- R1: `show ip route 172.20.0.0` shows `D EX ... [170/...]`
- R3: `show ip route 192.168.1.0` shows `O E2 ... [110/20]`
- `ping 172.20.0.1 source 192.168.1.1` works

**Experiments**
- Remove `subnets` from OSPF and see which routes disappear
- Remove the `metric` on the EIGRP redistribute line and watch the OSPF routes vanish from R1
- Change the OSPF redistribution to `metric-type 1 metric 50` and compare the `O E1` metric on R3 with `O E2`
- Add `redistribute connected` for a loopback that is not in either protocol

### Lab 2: Two redistribution points and loop prevention with tags

**Topology**

<img width="1568" height="372" alt="lab2-topology" src="https://github.com/user-attachments/assets/2d2ddf20-61f7-4aaf-8502-a2a38ee99281" />


| Link | Subnet | Addresses |
|---|---|---|
| R1 – R2 | 10.0.12.0/30 | R1 .1, R2 .2 (EIGRP) |
| R1 – R3 | 10.0.13.0/30 | R1 .1, R3 .2 (EIGRP) |
| R2 – R4 | 10.0.24.0/30 | R2 .1, R4 .2 (OSPF) |
| R3 – R4 | 10.0.34.0/30 | R3 .1, R4 .2 (OSPF) |
| Loopbacks | | R1 Lo1 192.168.1.1/24 (EIGRP), R4 Lo1 172.20.0.1/24 (OSPF) |

**Steps**
1. Run EIGRP AS 100 on R1, R2 (toward R1) and R3 (toward R1). Run OSPF on R2 (toward R4), R3 (toward R4) and R4
2. Redistribute **both ways on R2 and R3** (as in Lab 1, plain redistribution with no filtering)
3. With default ADs, check R2: `show ip route 172.20.0.0` uses the direct **OSPF** route (110). The copy learned from R3 through EIGRP is external (170), so the native route wins
4. **Simulate the feedback problem:** on R2 and R3 lower the EIGRP external AD:
```
router eigrp 100
 distance eigrp 90 105
```
   Now `show ip route 172.20.0.0` on R2 prefers the **EIGRP external copy (105)** that came around through R1 and R3 instead of the direct OSPF route. `traceroute` shows the longer detour. This is a suboptimal path, and in a failure it can become a **loop**
5. **Fix with tags** on both R2 and R3 (see section 5):
```
route-map EIGRP-TO-OSPF deny 10
 match tag 110
route-map EIGRP-TO-OSPF permit 20
 set tag 90
route-map OSPF-TO-EIGRP deny 10
 match tag 90
route-map OSPF-TO-EIGRP permit 20
 set tag 110
router ospf 1
 redistribute eigrp 100 subnets route-map EIGRP-TO-OSPF
router eigrp 100
 redistribute ospf 1 metric 100000 10 255 1 1500 route-map OSPF-TO-EIGRP
```
6. **Block the feedback on the link toward R1** (on R2 and R3) so the tagged copy isn't accepted back:
```
route-map BLOCK-FEEDBACK deny 10
 match tag 110
route-map BLOCK-FEEDBACK permit 20
router eigrp 100
 distribute-list route-map BLOCK-FEEDBACK in GigabitEthernet0/0
```
   (Apply it on the interface facing R1, not on R1 itself, because R1 needs those routes.)
7. Check `show ip route 172.20.0.0` and `show ip eigrp topology 172.20.0.0/24` for the **tag**. R2 should again use its direct OSPF route
8. Restore the default AD (`no distance eigrp 90 105`) once you understand the effect

**Learn:** why two-way redistribution at multiple points is risky, how AD and metrics reset cause feedback, and the "tag in, deny tag out" pattern.

### Lab 3: PBR to send different user groups through different ISPs

**Topology**

<img width="1568" height="404" alt="lab3-topology" src="https://github.com/user-attachments/assets/09ef9156-2728-49cd-b218-0103d47eb932" />


| Device | Interface | IP address |
|---|---|---|
| R1 | g0/1 (Users) / g0/2 (Guests) | 192.168.10.1/24 / 192.168.20.1/24 |
| R1 | g0/0 (ISP-A) / g0/3 (ISP-B) | 203.0.113.2/30 / 198.51.100.2/30 |
| ISP-A | g0/0 / Lo0 | 203.0.113.1/30 / 8.8.8.8/32 |
| ISP-B | g0/0 / Lo0 | 198.51.100.1/30 / 8.8.8.8/32 |

**Config (R1)**
```
ip route 0.0.0.0 0.0.0.0 203.0.113.1          ! normal default route via ISP-A

ip access-list extended USERS
 permit ip 192.168.10.0 0.0.0.255 any
ip access-list extended GUESTS
 permit ip 192.168.20.0 0.0.0.255 any
!
route-map PBR-LAN permit 10
 match ip address USERS
 set ip next-hop 203.0.113.1
route-map PBR-LAN permit 20
 match ip address GUESTS
 set ip next-hop 198.51.100.1
!
interface g0/1
 ip policy route-map PBR-LAN
interface g0/2
 ip policy route-map PBR-LAN
```
ISP-A and ISP-B need return routes to 192.168.10.0/24 and 192.168.20.0/24 via R1.

**Verify**
- From a Users PC: `traceroute 8.8.8.8` goes via **203.0.113.1** (ISP-A)
- From a Guest PC: `traceroute 8.8.8.8` goes via **198.51.100.1** (ISP-B). The routing table only has a default route toward ISP-A, so PBR is what sends Guests the other way
- `show ip policy` and `show route-map PBR-LAN` show packet counters increasing per sequence
- Remove `ip policy` from `g0/2` and see Guests go back to ISP-A (normal routing)
- Shut ISP-B's interface: Guests are **black-holed or fall back** depending on the platform. Fix in Lab 4 with tracking

**Learn:** PBR is applied inbound on the **source** interface, `set ip next-hop` overrides routing, unmatched traffic is routed normally.

### Lab 4: Application-based PBR with tracking and local PBR

**Topology**

<img width="1568" height="522" alt="lab4-topology" src="https://github.com/user-attachments/assets/0c05270d-6420-403b-8074-defaf1f8a88e" />


| Device | Interface | IP address |
|---|---|---|
| R1 | g0/1 (LAN) | 192.168.1.1/24 |
| R1 | g0/0 (ISP-A) / g0/3 (ISP-B) | 203.0.113.2/30 / 198.51.100.2/30 |
| ISP-A | g0/0 / Lo0 | 203.0.113.1/30 / 8.8.8.8/32 |
| ISP-B | g0/0 / Lo0 | 198.51.100.1/30 / 9.9.9.9/32 |

**Config (R1)**
```
ip route 0.0.0.0 0.0.0.0 203.0.113.1

! 1. Match web traffic
ip access-list extended WEB
 permit tcp 192.168.1.0 0.0.0.255 any eq 80
 permit tcp 192.168.1.0 0.0.0.255 any eq 443

! 2. Track ISP-B
ip sla 2
 icmp-echo 198.51.100.1 source-interface g0/3
 frequency 5
ip sla schedule 2 life forever start-time now
track 2 ip sla 2 reachability

! 3. Policy: web traffic via ISP-B only while it is reachable
route-map WEB-VIA-B permit 10
 match ip address WEB
 set ip next-hop verify-availability 198.51.100.1 10 track 2

interface g0/1
 ip policy route-map WEB-VIA-B
```

**Verify**
- From a LAN PC: browse or use `telnet 9.9.9.9 80` and see traffic via **ISP-B**. `ping` and other traffic still use **ISP-A** (default route)
- `show route-map WEB-VIA-B` shows the match counter increasing
- Shut ISP-B's link: `show track 2` goes Down and web traffic **falls back to the default route via ISP-A** (no black hole)
- Restore it and see web traffic return to ISP-B

**Extra: local PBR and marking**
```
! Traffic generated by R1 itself (pings, syslog, etc.) uses ISP-B
ip access-list extended R1-OWN
 permit icmp host 198.51.100.2 any
route-map LOCAL permit 10
 match ip address R1-OWN
 set ip next-hop 198.51.100.1
ip local policy route-map LOCAL

! Mark VoIP-sized packets with DSCP EF
route-map MARK permit 10
 match length 60 200
 set ip dscp ef
```

**Learn:** application-based PBR, `verify-availability` with IP SLA, graceful fallback, and `ip local policy` for router-originated traffic.

**Bonus labs**
- Redistribute a static default into OSPF with a tag and filter it at another router
- Redistribute RIP into OSPF to demonstrate the AD 120 vs 110 problem
- PBR with `set ip default next-hop` and compare it with `set ip next-hop`
- Use a prefix-list in a redistribution route-map to allow only certain networks

---

## Interview questions

### Redistribution: basics

1. **What is route redistribution and why is it needed?**
   Sharing routes from one routing source into another protocol. Needed for mergers, migrations and connecting to different protocols, and for injecting static/connected routes.

2. **Where do you configure redistribution?**
   On the boundary router, under the protocol that will **receive** the routes (`router ospf 1` → `redistribute eigrp 100`).

3. **What is a seed metric and why is it needed?**
   The starting metric for redistributed routes. Different protocols use incompatible metrics, so the receiving protocol must assign one.

4. **What are the default seed metrics for OSPF, EIGRP and RIP?**
   OSPF: 20 (BGP: 1). EIGRP: none, routes aren't redistributed. RIP: infinite, so routes are unreachable.

5. **What does the `subnets` keyword do in OSPF?**
   Allows subnetted routes to be redistributed. Without it only classful networks are.

6. **What is the AD of redistributed routes?**
   EIGRP external 170, OSPF external 110, RIP 120, and others use their normal values.

7. **What is the difference between E1 and E2?**
   E2 (default) keeps the seed metric unchanged; E1 adds the internal cost to the ASBR. E1 is preferred over E2.

8. **What does `redistribute connected` do?**
   Advertises connected networks into the protocol without enabling the protocol on those interfaces.

9. **Why is a route not redistributed even though the command is configured?**
   Not in the routing table from the source protocol, missing seed metric or `subnets`, a route-map blocking it, or an area type (stub) that blocks externals.

10. **Can iBGP routes be redistributed into an IGP?**
    Not by default (loop prevention). It needs `bgp redistribute-internal`, which should be used carefully with filtering.

### Loops and design

11. **What are the risks of mutual redistribution at more than one point?**
    Routing loops, route feedback and suboptimal routing, because metrics and AD change at each redistribution.

12. **Explain route feedback.**
    A route redistributed from A into B comes back into A through another ASBR with a better AD or metric than the native route, so it wins.

13. **How do you prevent redistribution loops?**
    Tag routes at the first redistribution and deny the tag at the second, filter with prefix-lists, adjust AD, use a single redistribution point, or use default routes and summarization.

14. **What is a route tag?**
    A number attached to a route that travels with it (in OSPF E2 and EIGRP external routes) used to identify its origin and apply policy.

15. **How does the "tag in, deny out" method work?**
    Routes redistributed from protocol A into B are tagged. When the other ASBR redistributes from B into A, it denies routes carrying that tag, so they can't return.

16. **A route-map used for redistribution has `permit 10` with a match, and nothing else. What happens to other routes?**
    They are denied by the implicit deny at the end of the route-map.

17. **How do you filter what is redistributed?**
    A route-map with `match ip address prefix-list` (or ACL), applied with `route-map NAME` on the `redistribute` command.

18. **What is the difference between a distribute-list, prefix-list and route-map?**
    A distribute-list applies an ACL/prefix-list to updates on a protocol or interface. A prefix-list matches prefixes and lengths. A route-map can match many things and also **set** attributes.

19. **Why does redistribution of RIP into OSPF cause trouble with two ASBRs?**
    The OSPF copy (AD 110) is preferred over the native RIP route (AD 120) on the other router, so traffic takes a suboptimal path or loops.

20. **How would you migrate a network from EIGRP to OSPF without downtime?**
    Run OSPF alongside EIGRP, redistribute both ways at one or two points with tags and filters, move segments gradually, check the AD (EIGRP internal 90 wins over OSPF 110), then remove EIGRP.

### PBR

21. **What is PBR and how is it different from normal routing?**
    PBR forwards traffic based on criteria like source, protocol or port using a route-map, and overrides the destination-based routing table for matching traffic.

22. **On which interface do you apply PBR?**
    On the **ingress** interface with `ip policy route-map NAME`.

23. **How do you apply PBR to traffic generated by the router?**
    `ip local policy route-map NAME`.

24. **What happens to traffic that doesn't match the PBR route-map?**
    It is routed normally using the routing table.

25. **In PBR, what does a `deny` in the route-map or ACL do?**
    It means "don't policy-route this traffic". The packet is forwarded normally, not dropped.

26. **`set ip next-hop` vs `set ip default next-hop`?**
    `set ip next-hop` always overrides the routing table; `set ip default next-hop` is used only if the routing table has no specific route (only a default or nothing).

27. **What if the PBR next hop goes down?**
    Traffic may be black-holed if the link stays up. Use `set ip next-hop verify-availability ... track` with IP SLA so the policy is dropped and traffic uses normal routing.

28. **How do you send web traffic out a different ISP than other traffic?**
    ACL matching TCP 80/443, a route-map with `set ip next-hop` to the second ISP, applied inbound on the LAN interface.

29. **How do you check if PBR is working?**
    `show ip policy`, `show route-map` for counters, `traceroute` with source, and `debug ip policy` with care.

30. **What are the limitations of PBR?**
    Hard to scale and manage, performance and TCAM limits on some platforms, no automatic failover without tracking, and it can cause asymmetric routing.

31. **What other uses does PBR have besides path selection?**
    Marking DSCP or precedence for QoS, forcing traffic through a firewall or proxy, and using different VRFs.

32. **What alternatives to PBR exist for influencing the path?**
    Floating static routes, BGP attributes, VRFs and ECMP.

### Scenarios

33. **After redistributing OSPF into EIGRP, EIGRP routers don't see the OSPF routes. First check?**
    The EIGRP seed metric on the `redistribute` command.

34. **After redistributing EIGRP into OSPF you only see some of the routes. Why?**
    `subnets` is missing, so only classful networks come through.

35. **Two ASBRs are redistributing both ways and users report slow and strange paths. What do you check?**
    The routing table and AD for the affected prefixes, route tags, and whether redistributed routes have a better AD than native ones. Add tag filtering and fix the AD.

36. **Guest users must always use ISP-B, everyone else ISP-A. How?**
    PBR on the guest interface with an ACL for the guest subnet and `set ip next-hop` toward ISP-B, with tracking for failover.

37. **Why can't redistribution move a route between two OSPF areas?**
    Redistribution is between routing sources, not areas. Inter-area routes are already shared by OSPF itself (Type 3 LSAs).

38. **You apply PBR but traffic still takes the old path. What do you check?**
    Is the policy on the correct (ingress) interface, does the ACL actually match (`show access-lists`), route-map sequence order, `show route-map` counters, and does CEF/hardware support it?

39. **What happens to a stub area when you redistribute routes in a router inside it?**
    Stub areas don't allow external routes (Type 5). Use an **NSSA** so the router can inject Type 7 routes.

40. **How would you design redistribution for a company merger with EIGRP on one side and OSPF on the other?**
    Prefer **one** redistribution point or two with tags, summarize at the boundary, send only the needed routes (prefix-lists), set clear seed metrics, document AD behavior, and monitor for loops.

---

## My notes

Chetan Amminabhavi
