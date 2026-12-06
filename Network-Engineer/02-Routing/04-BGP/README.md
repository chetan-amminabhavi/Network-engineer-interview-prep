# BGP (Border Gateway Protocol)

## Concepts checklist

- [ ] iBGP vs eBGP
- [ ] Neighbor states (Idle to Established)
- [ ] Message types and timers
- [ ] Path attributes and best path selection
- [ ] Weight, Local preference, AS-path prepend, MED
- [ ] iBGP split horizon, next-hop-self, full mesh
- [ ] Route reflectors and confederations
- [ ] Communities, route maps, prefix lists, AS-path filters
- [ ] Route aggregation and summarization
- [ ] Multihoming and traffic engineering (inbound vs outbound)
- [ ] BGP security and stability features
- [ ] BGP troubleshooting
- [ ] Labs 1 to 4 completed

---

## 1. Overview

| Item | Value |
|---|---|
| Type | Path-vector, Exterior Gateway Protocol (EGP) |
| Standard | RFC 4271 (BGP-4) |
| Transport | **TCP port 179** (reliable delivery handled by TCP) |
| Administrative distance | **eBGP 20**, **iBGP 200**, locally originated 200 |
| Metric | No single metric; uses **path attributes** |
| Updates | Incremental, only on change (no periodic full updates) |
| Loop prevention (eBGP) | Router rejects routes containing **its own AS** in AS_PATH |
| Loop prevention (iBGP) | **iBGP split horizon**: routes learned from an iBGP peer are not sent to other iBGP peers |
| Neighbors | Manually configured (no auto discovery) |
| Use cases | Internet routing, ISP peering, multihoming, data center fabrics (EVPN), SD-WAN, MPLS VPN |

**Why BGP is different from IGPs:** OSPF/EIGRP find the *fastest* path inside one organization. BGP chooses paths between organizations based on **policy** (business rules), and it scales to the full Internet table (over 1 million IPv4 routes).

---

## 2. AS numbers

| Range | Type |
|---|---|
| 1 – 64,495 | Public 2-byte ASNs |
| **64,512 – 65,534** | **Private 2-byte ASNs** |
| 65,535 | Reserved |
| 4,200,000,000 – 4,294,967,294 | Private 4-byte ASNs |

Private ASNs must be removed before advertising to the Internet: `neighbor x.x.x.x remove-private-as`

---

## 3. iBGP vs eBGP

| Feature | eBGP | iBGP |
|---|---|---|
| Peers | Different AS | Same AS |
| AD | 20 | 200 |
| Default TTL | **1** (directly connected) | 255 |
| NEXT_HOP | Changed to self | **Not changed** (needs `next-hop-self`) |
| AS_PATH | Own AS prepended | Not modified |
| Local Preference | Not sent | Sent |
| Re-advertising | Routes passed to all peers | Not passed to other iBGP peers (split horizon) |
| Usual peering | Physical interface IPs | **Loopbacks** (with `update-source`) |

---

## 4. Message types

| Type | Name | Purpose |
|---|---|---|
| 1 | **Open** | Start session; carries AS number, hold time, router ID, capabilities |
| 2 | **Update** | Advertise new routes (NLRI + attributes) or withdraw routes |
| 3 | **Notification** | Error; session is torn down |
| 4 | **Keepalive** | Keep session up |
| 5 | **Route-refresh** | Ask a peer to resend its routes (soft reset) |

**Timers (Cisco default):** Keepalive **60s**, Hold time **180s**. Negotiated to the lower hold time of the two peers.

---

## 5. Neighbor states (Finite State Machine)

| State | What happens |
|---|---|
| **Idle** | Waiting to start; refuses connections. Returns here after errors |
| **Connect** | Trying to complete the TCP 3-way handshake |
| **Active** | TCP failed; actively retrying the connection |
| **OpenSent** | TCP up, Open message sent, waiting for peer's Open |
| **OpenConfirm** | Open received and accepted, waiting for Keepalive |
| **Established** | Session up; Updates exchanged |

**Common stuck states:**
- **Stuck in Active / Idle**: TCP can't come up. Check reachability, wrong neighbor IP, wrong remote-as, missing `update-source`, missing `ebgp-multihop`, ACL/firewall blocking TCP 179
- **Flapping between OpenSent and Idle**: parameter mismatch in Open (AS number, authentication, router ID conflict)
- **Idle (Admin)**: neighbor is shut down (`neighbor x.x.x.x shutdown`)
- **Idle (PfxCt)**: maximum-prefix limit exceeded

In `show ip bgp summary`, a **number** in the State/PfxRcd column means **Established** (it shows prefixes received).

---

## 6. BGP tables

| Table | Command | Contents |
|---|---|---|
| Neighbor table | `show ip bgp summary` | Peers and states |
| BGP table (Loc-RIB) | `show ip bgp` | All received paths, best marked with `>` |
| Adj-RIB-In | `show ip bgp neighbors x received-routes` | Routes from a peer before inbound policy (needs soft-reconfiguration inbound) |
| Adj-RIB-Out | `show ip bgp neighbors x advertised-routes` | Routes sent to a peer after outbound policy |
| Routing table | `show ip route bgp` | Best BGP routes installed in RIB |

**`show ip bgp` codes:** `*` valid, `>` best, `i` (left) learned via iBGP, `r` RIB-failure, `s` suppressed, `d` dampened.
**Origin codes (right):** `i` IGP, `e` EGP, `?` incomplete.

---

## 7. Path attributes

| Category | Attributes | Meaning |
|---|---|---|
| **Well-known mandatory** (must be in every Update) | **AS_PATH**, **NEXT_HOP**, **ORIGIN** | Must be recognized and present |
| **Well-known discretionary** | **LOCAL_PREF**, ATOMIC_AGGREGATE | Recognized by all, optional to include |
| **Optional transitive** | AGGREGATOR, **COMMUNITY** | Passed on even if not understood |
| **Optional non-transitive** | **MED**, ORIGINATOR_ID, CLUSTER_LIST | Not passed beyond the neighbor AS |
| Cisco proprietary (local only) | **WEIGHT** | Never advertised |

### Key attributes in detail

| Attribute | Scope | Default | Preference | Influences |
|---|---|---|---|---|
| **Weight** | Local router only | 0 (32768 for locally originated) | **Higher** | Outbound traffic from that router |
| **Local Preference** | Whole AS (iBGP) | 100 | **Higher** | Outbound traffic from the AS |
| **AS_PATH** | Global | – | **Shorter** | Inbound (via prepending) |
| **ORIGIN** | Global | – | IGP (i) < EGP (e) < Incomplete (?) | – |
| **MED** | Between neighboring ASes | 0 on Cisco | **Lower** | Inbound traffic from a neighbor AS |
| **Community** | Policy tag | none | – | Signals policy to other routers/ASes |

---

## 8. Best path selection (Cisco order)

Before comparing: the **NEXT_HOP must be reachable** and the path must be valid (no own AS in AS_PATH).

| # | Rule | Prefer |
|---|---|---|
| 1 | **Weight** | Highest |
| 2 | **Local Preference** | Highest |
| 3 | **Locally originated** (network, aggregate, redistribute) | Local over learned |
| 4 | **AS_PATH length** | Shortest |
| 5 | **Origin** | IGP < EGP < Incomplete |
| 6 | **MED** | Lowest (only compared between paths from the same neighbor AS by default) |
| 7 | **eBGP over iBGP** | eBGP |
| 8 | **IGP metric to NEXT_HOP** | Lowest |
| 9 | Multipath check (if `maximum-paths` is configured, install equal paths) | – |
| 10 | **Oldest eBGP path** | Oldest (stability) |
| 11 | **Lowest BGP router ID** | Lowest |
| 12 | Shortest CLUSTER_LIST | Shortest |
| 13 | **Lowest neighbor IP** | Lowest |

**Mnemonic:** "**W**e **L**ove **O**ranges **AS** **O**ranges **M**ean **P**ure **R**efreshment"
= Weight, Local pref, Originate, AS path, Origin, MED, Paths (eBGP over iBGP), Router ID (with IGP metric and age in between).

**Interview tip:** Weight and Local Preference control **outbound** traffic (how you leave your AS). AS-path prepend, MED and communities try to control **inbound** traffic (how others reach you). Inbound control is never guaranteed, because the other AS makes the final decision.

---

## 9. iBGP rules and scaling

### iBGP split horizon
A route learned from an iBGP peer is **not** advertised to another iBGP peer. This prevents loops (AS_PATH doesn't change inside the AS), but it means you need one of:
- **Full mesh**: every iBGP router peers with every other one: `n(n-1)/2` sessions (10 routers = 45 sessions)
- **Route reflectors**
- **Confederations**

### NEXT_HOP problem
iBGP keeps the eBGP next hop unchanged. If internal routers can't reach that external IP, the route is not usable (not marked `>`).
Fix: `neighbor x.x.x.x next-hop-self` on the edge router, or advertise the external link into the IGP.

### Synchronization (legacy)
Old rule: don't use an iBGP route until the same route is learned via the IGP. **Disabled by default** since IOS 12.2(8)T.

### Peering with loopbacks
```
neighbor 2.2.2.2 remote-as 65001
neighbor 2.2.2.2 update-source Loopback0
```
The loopback must be reachable via the IGP. For **eBGP** loopback peering also add `neighbor x ebgp-multihop 2` (or `disable-connected-check`).

---

## 10. Route reflectors (RR)

- An RR is allowed to reflect iBGP routes to other iBGP peers
- Roles: **RR**, **RR clients**, **non-clients**
- Only the RR is configured: `neighbor x.x.x.x route-reflector-client`

**Reflection rules:**
| Route learned from | RR sends it to |
|---|---|
| eBGP peer | Clients, non-clients and eBGP peers |
| **Client** | Clients, non-clients and eBGP peers |
| **Non-client** | Clients and eBGP peers (**not** other non-clients) |

**Loop prevention:**
- **ORIGINATOR_ID**: router ID of the route's originator; a router ignores routes with its own ID
- **CLUSTER_LIST**: list of cluster IDs the route passed through; an RR ignores routes with its own cluster ID

Best practice: two RRs per cluster for redundancy. The RR does **not** change NEXT_HOP by default.

---

## 11. Confederations

- Split one large AS into smaller **sub-ASes** (usually private ASNs)
- eBGP-like sessions between sub-ASes, but LOCAL_PREF, MED and NEXT_HOP are kept as in iBGP
- To the outside world it looks like one AS

```
router bgp 65001                      ! sub-AS
 bgp confederation identifier 100      ! public AS seen outside
 bgp confederation peers 65002 65003   ! other sub-ASes
```

RR vs Confederation: RRs are simpler and more common; confederations are used in very large or merged networks.

---

## 12. Communities

A 32-bit tag (written as `AS:value`, e.g. `65001:100`) attached to routes to signal policy.

| Well-known community | Meaning |
|---|---|
| **NO_EXPORT** | Don't advertise outside the AS (or confederation) |
| **NO_ADVERTISE** | Don't advertise to any peer |
| **LOCAL_AS** (no-export-subconfed) | Don't advertise outside the local sub-AS |
| INTERNET | Advertise normally |

Communities are **not sent by default** on Cisco:
```
neighbor x.x.x.x send-community            ! standard
neighbor x.x.x.x send-community both       ! standard + extended
ip bgp-community new-format                ! show as AS:value
```

Common use: an ISP publishes communities like `ISP-AS:80` (set local-pref 80 at ISP) so customers can control how the ISP treats their routes. Also used for **RTBH** (remote triggered black hole) to drop DDoS traffic.

---

## 13. Filtering and policy tools

| Tool | Matches on | Example |
|---|---|---|
| **Prefix list** | Prefix and length | `ip prefix-list ALLOW seq 5 permit 10.0.0.0/8 le 24` |
| **AS-path access list** | AS_PATH (regex) | `ip as-path access-list 1 permit ^65002$` |
| **Community list** | Communities | `ip community-list 1 permit 65001:100` |
| **Route map** | Combines matches + sets attributes | match prefix-list, set local-preference |
| Distribute list | ACL / prefix list | Older method |

**Common AS-path regex:**
| Regex | Meaning |
|---|---|
| `^$` | Locally originated routes (empty AS path) |
| `^65002_` | Learned from AS 65002 |
| `_65003$` | Originated by AS 65003 |
| `_65004_` | Passed through AS 65004 |
| `.*` | Anything |

**Important:** a route map has an **implicit deny** at the end. Add an empty `permit` sequence at the end if other routes should pass.

```
route-map FROM-ISP1 permit 10
 match ip address prefix-list IMPORTANT
 set local-preference 200
route-map FROM-ISP1 permit 20          ! allow everything else unchanged
```

---

## 14. Advertising routes

| Method | Notes |
|---|---|
| `network x.x.x.x mask y.y.y.y` | Prefix must exist **exactly** (same mask) in the routing table. Origin = IGP |
| `redistribute ospf 1` | Origin = Incomplete (`?`). Filter with route maps |
| `aggregate-address` | Summarize; needs at least one more-specific route in the BGP table |

```
aggregate-address 172.16.0.0 255.255.0.0 summary-only   ! send only the summary
aggregate-address 172.16.0.0 255.255.0.0 as-set         ! keep AS info to avoid loops
```

Tip: to advertise a summary with `network`, create a static route to Null0: `ip route 172.16.0.0 255.255.0.0 Null0`

---

## 15. Multihoming and traffic engineering

| Design | Description |
|---|---|
| Single-homed | One link to one ISP (BGP often not needed) |
| Dual-homed | Two links to the **same** ISP |
| Single multihomed | One link each to **two** ISPs |
| Dual multihomed | Two links each to two ISPs |

**Don't become a transit AS:** when connected to two ISPs, only advertise your own prefixes:
```
ip as-path access-list 10 permit ^$
neighbor <ISP> filter-list 10 out
```

**Traffic engineering summary:**
| Goal | Tool |
|---|---|
| Choose exit link (outbound) on one router | Weight |
| Choose exit link (outbound) for the whole AS | **Local Preference** |
| Influence which link others use to reach you (inbound) | **AS-path prepend**, MED, communities, advertising more specific prefixes on the preferred link |
| Load sharing over multiple paths | `maximum-paths` (eBGP) / `maximum-paths ibgp` |

---

## 16. Stability, security and modern features

| Feature | Purpose | Command |
|---|---|---|
| MD5 / TCP-AO authentication | Protect session | `neighbor x password <key>` |
| **Maximum-prefix** | Protect from route leaks / full table by mistake | `neighbor x maximum-prefix 1000 80` |
| GTSM / TTL security | Drop spoofed packets from far away | `neighbor x ttl-security hops 1` |
| **BFD** | Sub-second failure detection | `neighbor x fall-over bfd` |
| Graceful restart | Keep forwarding during control-plane restart | `bgp graceful-restart` |
| Route refresh / soft reset | Apply new policy without tearing session | `clear ip bgp x soft in/out` |
| Soft reconfiguration inbound | Store received routes before policy (uses memory) | `neighbor x soft-reconfiguration inbound` |
| Route dampening | Suppress flapping routes | `bgp dampening` |
| **RPKI / ROV** | Validate that an AS is allowed to originate a prefix (stops hijacks) | Origin validation with RPKI servers |
| ADD-PATH | Advertise more than one path per prefix | Used with RRs for faster convergence |
| **MP-BGP** | Address families beyond IPv4 unicast: IPv6, VPNv4 (MPLS L3VPN), **EVPN** (VXLAN data centers) | `address-family ...` |

**Product company favourites:** BGP in data centers (eBGP in leaf-spine fabrics, RFC 7938), EVPN-VXLAN, RPKI, route leaks and hijacks, BFD and fast convergence.

---

## Key commands

### Basic configuration

```
router bgp 65001
 bgp router-id 1.1.1.1
 bgp log-neighbor-changes
 neighbor 203.0.113.2 remote-as 65002          ! eBGP
 neighbor 2.2.2.2 remote-as 65001              ! iBGP
 neighbor 2.2.2.2 update-source Loopback0
 neighbor 2.2.2.2 next-hop-self
 !
 address-family ipv4 unicast
  network 192.168.10.0 mask 255.255.255.0
  neighbor 203.0.113.2 activate
  neighbor 2.2.2.2 activate
 exit-address-family
```

### Verification

```
show ip bgp summary                           ! neighbors, state, prefixes received
show ip bgp                                   ! BGP table, best path marked >
show ip bgp 192.168.10.0                      ! all paths and why one is best
show ip bgp neighbors 203.0.113.2             ! timers, capabilities, last reset reason
show ip bgp neighbors 203.0.113.2 advertised-routes
show ip bgp neighbors 203.0.113.2 received-routes   ! needs soft-reconfiguration inbound
show ip bgp neighbors 203.0.113.2 routes      ! accepted routes after policy
show ip route bgp
show ip bgp regexp ^65002_
show ip bgp community 65001:100
show tcp brief | include 179
```

### Troubleshooting

```
debug ip bgp                                  ! session events
debug ip bgp updates                          ! update processing (careful in production)
clear ip bgp *                                ! hard reset (disruptive, avoid)
clear ip bgp 203.0.113.2 soft in              ! re-apply inbound policy
clear ip bgp 203.0.113.2 soft out             ! re-send routes with new outbound policy
```

---

## Troubleshooting checklist

**Neighbor not Established**
1. Can you ping the neighbor IP? From the right source (`ping x source lo0`)?
2. Correct neighbor IP and `remote-as` on both sides?
3. Peering with loopbacks? Check `update-source` and IGP route to the loopback
4. eBGP not directly connected? Add `ebgp-multihop`
5. TCP 179 blocked by ACL/firewall? `show tcp brief`
6. Authentication password matches?
7. Duplicate router ID?
8. Neighbor shut down or max-prefix exceeded? `show ip bgp summary`
9. Check last reset reason: `show ip bgp neighbors x | include Last reset`

**Neighbor up but route missing / not best**
1. Is it advertised? `network` mask must match the RIB exactly
2. Filtered by prefix list / route map / filter list? (Remember implicit deny)
3. Next hop reachable? Missing `next-hop-self` on iBGP?
4. iBGP split horizon? Need full mesh or RR
5. Route received but not best? Walk the best path algorithm with `show ip bgp <prefix>`
6. `r` RIB-failure? A better AD route already exists (e.g. OSPF 110 beats iBGP 200)
7. Own AS in AS_PATH (looped)? Check with `allowas-in` only if the design needs it

---

## Labs

All labs work in **CML** or **EVE-NG** with IOSv/CSR routers. Use loopbacks as test networks.

### Lab 1: Basic eBGP

**Topology**
```
[R1 AS 65001] 10.0.12.0/30 [R2 AS 65002]
 Lo0 1.1.1.1/32               Lo0 2.2.2.2/32
 Lo1 192.168.1.0/24           Lo1 192.168.2.0/24
```
<img width="1504" height="376" alt="image" src="https://github.com/user-attachments/assets/8756f387-61f7-4004-89ad-8765b69734d3" />

**Config**
```
! R1
interface g0/0
 ip address 10.0.12.1 255.255.255.252
router bgp 65001
 bgp router-id 1.1.1.1
 neighbor 10.0.12.2 remote-as 65002
 network 192.168.1.0 mask 255.255.255.0

! R2
interface g0/0
 ip address 10.0.12.2 255.255.255.252
router bgp 65002
 bgp router-id 2.2.2.2
 neighbor 10.0.12.1 remote-as 65001
 network 192.168.2.0 mask 255.255.255.0
```

**Verify**
- `show ip bgp summary` shows a prefix count (Established)
- `show ip bgp` shows the remote /24 with AS_PATH 65002
- `ping 192.168.2.1 source 192.168.1.1`

**Break and fix**
- Change `remote-as` to a wrong AS. Watch the state and the Notification in `debug ip bgp`
- Change the network mask to /16. Route is not advertised (no exact match in RIB)

### Lab 2: iBGP with loopbacks and next-hop-self

**Topology**
```
[ISP R4 AS 65100] --- [R1] --- [R2] --- [R3]
                      (AS 65001, OSPF area 0 inside, iBGP full mesh on loopbacks)
```
<img width="1568" height="294" alt="image" src="https://github.com/user-attachments/assets/c7d11d0a-3f57-41c6-a7b2-3c76ca43a457" />

**Steps**
1. Run OSPF on R1, R2, R3 and advertise loopbacks
2. iBGP full mesh between R1, R2, R3 using `update-source Loopback0`
3. eBGP between R1 and R4; R4 advertises `8.8.8.0/24`
4. Check R3: route shows but is not best (`*` without `>`) because next hop 10.0.14.x is unknown
5. Add `neighbor x next-hop-self` on R1 toward R2 and R3. Route becomes best

```
! R1 key lines
router bgp 65001
 neighbor 2.2.2.2 remote-as 65001
 neighbor 2.2.2.2 update-source Loopback0
 neighbor 2.2.2.2 next-hop-self
 neighbor 3.3.3.3 remote-as 65001
 neighbor 3.3.3.3 update-source Loopback0
 neighbor 3.3.3.3 next-hop-self
 neighbor 10.0.14.2 remote-as 65100
```

**Learn:** iBGP next hop behaviour, loopback peering, why the IGP is needed under iBGP.

### Lab 3: Dual ISP path manipulation

**Topology**
```
              [ISP-A AS 65010]        [ISP-B AS 65020]
                     |                       |
                   [R1] ------ iBGP ------ [R2]
                          (Customer AS 65001)
                       LAN 172.16.0.0/16 behind both
```
<img width="1025" height="1176" alt="image" src="https://github.com/user-attachments/assets/704535aa-cd5d-4e57-a0bc-55616c3be043" />

**Goals**
1. **Outbound:** all traffic leaves via ISP-A (Local Preference 200 on routes from ISP-A)
2. **Inbound:** ISP-B is backup for incoming traffic (prepend AS 3 times toward ISP-B)
3. **No transit:** customer AS must not pass routes between ISPs

```
! R1 (to ISP-A): prefer for outbound
route-map ISP-A-IN permit 10
 set local-preference 200
router bgp 65001
 neighbor <ISP-A> route-map ISP-A-IN in

! R2 (to ISP-B): make inbound path look longer
route-map ISP-B-OUT permit 10
 set as-path prepend 65001 65001 65001
router bgp 65001
 neighbor <ISP-B> route-map ISP-B-OUT out

! Both routers: advertise only our own prefixes
ip as-path access-list 10 permit ^$
router bgp 65001
 neighbor <ISP> filter-list 10 out
```

**Verify**
- On R2: `show ip bgp` shows best path via R1 (Local Pref 200)
- On ISP-B: `show ip bgp 172.16.0.0` shows the longer AS path
- Shut the ISP-A link and confirm failover to ISP-B
- Use `clear ip bgp * soft` after policy changes

### Lab 4: Route reflector

**Topology**
```
        [R1 - RR]
        /   |   \
      R2   R3   R4      (all AS 65001, clients of R1, no iBGP between clients)
```
<img width="1356" height="888" alt="image" src="https://github.com/user-attachments/assets/b5a6460e-3bc2-4093-8123-da31aafbb026" />

**Steps**
1. Remove the full mesh; only peer R2, R3, R4 with R1
2. On R1: `neighbor x route-reflector-client` for each client
3. Advertise a loopback from R2 and confirm R3 and R4 learn it
4. Check `show ip bgp <prefix>` on R3: look for **Originator** and **Cluster list**

**Bonus labs**
- Communities: tag routes with `65001:100` on R2 and set Local Preference based on the community on R1
- BFD with BGP: `neighbor x fall-over bfd`, then shut an interface and compare failover time
- Maximum-prefix: limit a neighbor to 2 prefixes and advertise 3
- IPv6 BGP with `address-family ipv6`

---

## Interview questions

### Fundamentals

1. **What is BGP and why is it called a path-vector protocol?**
   BGP is the EGP of the Internet. Each route carries the list of ASes it passed through (AS_PATH), so routers choose paths based on that path and other attributes, not only a metric.

2. **Which port and transport does BGP use, and why TCP?**
   TCP 179. TCP gives reliable, ordered delivery, so BGP doesn't need its own acknowledgements or periodic refreshes.

3. **What is the AD of eBGP and iBGP?**
   eBGP 20, iBGP 200. iBGP is high so internal IGP routes are preferred over iBGP-learned paths.

4. **Explain the BGP neighbor states.**
   Idle → Connect → Active → OpenSent → OpenConfirm → Established.

5. **Neighbor is stuck in Active. What do you check?**
   TCP can't come up: reachability, correct neighbor IP and AS, update-source, ebgp-multihop, ACL on TCP 179, authentication.

6. **What are the BGP message types?**
   Open, Update, Notification, Keepalive, Route-refresh.

7. **What are the default keepalive and hold timers?**
   60 and 180 seconds on Cisco; the lower hold time is negotiated.

8. **Difference between iBGP and eBGP?**
   See section 3 (TTL, next hop, AS_PATH, AD, split horizon).

### Attributes and path selection

9. **List the BGP best path selection order.**
   Weight, Local Pref, Locally originated, AS_PATH, Origin, MED, eBGP over iBGP, IGP metric to next hop, oldest eBGP, router ID, cluster list, neighbor IP.

10. **Difference between Weight and Local Preference?**
    Weight is Cisco-only and local to one router. Local Preference is shared with all iBGP peers in the AS. Both prefer higher and control outbound traffic.

11. **Difference between Local Preference and MED?**
    Local Pref: inside your AS, higher wins, controls your outbound traffic. MED: sent to a neighboring AS, lower wins, suggests how they should enter your AS.

12. **What are the well-known mandatory attributes?**
    AS_PATH, NEXT_HOP, ORIGIN.

13. **What is the difference between transitive and non-transitive attributes?**
    Optional transitive attributes are passed on even if a router doesn't understand them (Community). Non-transitive ones are dropped (MED beyond the neighbor AS).

14. **When is MED compared?**
    By default only between paths from the same neighboring AS. `bgp always-compare-med` changes that.

15. **What does the ORIGIN attribute show?**
    How the route entered BGP: `i` network command, `e` EGP (obsolete), `?` redistributed.

### iBGP and scaling

16. **Why doesn't iBGP advertise routes learned from another iBGP peer?**
    AS_PATH doesn't change inside an AS, so it can't detect loops. iBGP split horizon prevents loops instead.

17. **How do you solve the iBGP full mesh problem?**
    Route reflectors or confederations.

18. **Explain route reflector rules.**
    Client routes go to everyone. Non-client routes go to clients and eBGP only. eBGP routes go to everyone.

19. **How do route reflectors prevent loops?**
    ORIGINATOR_ID and CLUSTER_LIST.

20. **Why is next-hop-self needed?**
    iBGP keeps the external next hop. Internal routers may not have a route to it, so the path is unusable.

21. **Why peer iBGP on loopbacks?**
    The session stays up if one physical path fails, as long as the IGP has another route to the loopback.

### Policy and traffic engineering

22. **How do you make all outbound traffic use ISP-A?**
    Set a higher Local Preference on routes received from ISP-A.

23. **How do you make inbound traffic prefer ISP-A?**
    Prepend your AS toward ISP-B, send a lower MED to ISP-A (same ISP only), use ISP communities, or advertise more specific prefixes via ISP-A.

24. **How do you prevent your AS from becoming a transit AS?**
    Advertise only your own prefixes, e.g. AS-path filter `^$` outbound, or prefix lists.

25. **What is a BGP community and why use NO_EXPORT?**
    A tag for policy. NO_EXPORT stops a route from leaving your AS, e.g. for more specific prefixes used only with your ISP.

26. **What does the regex `^$` match?**
    Routes with an empty AS path, i.e. locally originated routes.

27. **What happens if a route map has no permit at the end?**
    The implicit deny drops all other routes.

28. **Your network command isn't advertising the route. Why?**
    The exact prefix and mask must be in the routing table.

### Stability and modern BGP

29. **How do you apply a policy change without resetting the session?**
    Soft reset: `clear ip bgp x soft in/out` (uses route refresh).

30. **What is maximum-prefix and why use it?**
    Limits routes accepted from a peer, protecting the router if the peer leaks a full table.

31. **How can you speed up BGP failure detection?**
    BFD, lower timers, and fast external fallover.

32. **What is a BGP hijack or route leak, and how is it prevented?**
    A hijack is an AS advertising prefixes it doesn't own. A leak is routes passed where they shouldn't be. Prevent with prefix filters, max-prefix, RPKI origin validation and IRR-based filters.

33. **What is MP-BGP?**
    Multiprotocol BGP carries other address families: IPv6, VPNv4 for MPLS L3VPN, and EVPN for VXLAN data centers.

34. **Why do large data centers use eBGP inside the fabric?**
    Simple, scalable, clear failure domains, good multipath (ECMP) support and policy control (RFC 7938).

### Scenario questions (product companies)

35. **Users reach the Internet, but your public prefix isn't reachable from outside. Steps?**
    Check `advertised-routes` to the ISP, check the network statement or aggregate matches the RIB, check outbound filters, confirm with the ISP or a looking glass that they receive and accept it (their prefix filters / IRR / RPKI).

36. **Two ISPs, both links up, but all incoming traffic uses one link. How do you balance it?**
    Split your prefix into more specific halves and advertise each half to a different ISP (plus the aggregate to both for backup), or prepend selectively, or use ISP communities.

37. **A BGP session keeps flapping every 3 minutes. Likely cause?**
    Hold timer expiry: keepalives lost (link congestion, CPU, MTU issues on large updates) or an unstable path to the peer's loopback.

38. **iBGP route is in the BGP table but not in the routing table (`r` RIB-failure). Why?**
    Another source with better AD (e.g. OSPF or static) already has that prefix in the RIB.

39. **After adding a new route map, nothing changed. Why?**
    The policy wasn't applied to existing routes. Run a soft reset.

40. **How would you design BGP for an enterprise with two data centers and two ISPs?**
    eBGP to each ISP, iBGP (or RRs) between edge routers, Local Preference for preferred exit, prepend/communities for inbound, no-transit filters, max-prefix, BFD, and advertise only owned prefixes with a summary.

---

## My notes
Chetan Amminabhavi
