# EIGRP (Enhanced Interior Gateway Routing Protocol)

## Concepts checklist

- [ ] EIGRP basics, packet types, RTP
- [ ] Neighbor requirements and troubleshooting
- [ ] DUAL: successor, feasible successor, FD, RD, feasibility condition
- [ ] Metric calculation (classic and wide)
- [ ] Passive vs Active state, Stuck in Active (SIA)
- [ ] Unequal cost load balancing (variance)
- [ ] Summarization, stub routing, query scoping
- [ ] Default route and redistribution
- [ ] Named mode and authentication
- [ ] Labs 1 to 4 completed

---

## 1. Overview

| Item | Value |
|---|---|
| Type | Advanced distance-vector (hybrid), Interior Gateway Protocol |
| Origin | Cisco; basic functionality published as RFC 7868 (informational) |
| Algorithm | **DUAL** (Diffusing Update Algorithm) |
| Transport | **IP protocol 88** (not TCP/UDP), with its own reliable transport (**RTP**) |
| Multicast | **224.0.0.10** (IPv4), **FF02::A** (IPv6) |
| Administrative distance | **Internal 90**, **External 170**, **Summary 5** |
| Metric | Composite: bandwidth + delay (default); load, reliability optional |
| Updates | Partial and bounded: only changed routes, only to affected routers. No periodic full updates |
| Load balancing | Equal cost (default 4 paths) **and unequal cost** (variance) |
| Hello / Hold timers | **5 / 15 s** on most links; 60 / 180 s on slow multipoint links (T1 or lower) |
| Modes | Classic mode (`router eigrp 100`) and **Named mode** (`router eigrp NAME`) |
| Router ID | Manual > highest loopback IP > highest physical IP |

## 2. EIGRP vs OSPF (very common question)

| Feature | EIGRP | OSPF |
|---|---|---|
| Type | Advanced distance-vector | Link-state |
| Standard | Cisco, partly open (RFC 7868) | Open standard |
| Metric | Bandwidth + delay | Cost (bandwidth) |
| AD | 90 / 170 | 110 |
| Topology knowledge | Only neighbor's advertised routes | Full topology of the area (LSDB) |
| Hierarchy | Flat (summarize anywhere) | Areas, must connect to Area 0 |
| Unequal cost load balancing | **Yes** | No |
| Convergence | Very fast with a feasible successor | Fast, but SPF recalculation needed |
| Timers must match? | **No** (hello/hold can differ) | Yes |
| Resource use | Lower CPU/memory | Higher in large areas |

---

## 3. Packet types and RTP

| Packet | Purpose | Reliable? |
|---|---|---|
| **Hello** | Discover and keep neighbors | No (multicast) |
| **Update** | Send routing information | **Yes** |
| **Query** | Ask neighbors for a route that was lost (no feasible successor) | **Yes** |
| **Reply** | Answer to a Query | **Yes** |
| **ACK** | Acknowledge reliable packets (a Hello with no data, unicast) | No |

RTP uses sequence numbers; if a reliable packet isn't acknowledged, it is retransmitted by unicast. After 16 failed retries the neighbor is dropped.

---

## 4. Neighbor requirements

These **must match**:
- **AS number**
- **K values** (metric weights)
- **Authentication** (type and key)
- **Same subnet** on the connecting interface (primary address)
- Interface must **not be passive**
- Hellos must not be blocked (ACL on IP protocol 88 / 224.0.0.10)

These do **not** need to match: Hello and Hold timers, router ID (but a **duplicate router ID** breaks external route learning).

**Neighbor not forming checklist**
1. Layer 1/2 up, ping the neighbor
2. `show ip eigrp interfaces`: is the interface in EIGRP? Is it passive?
3. `network` statement covers the interface IP (wildcard mask correct)?
4. Same AS, same K values? (`show ip protocols`)
5. Authentication mismatch? Look for "authentication mismatch" in `debug eigrp packets`
6. Same subnet?
7. ACL blocking protocol 88?
8. Duplicate router ID (check external routes missing)

---

## 5. DUAL terms

| Term | Meaning |
|---|---|
| **Feasible Distance (FD)** | The best total metric from this router to the destination |
| **Reported Distance (RD)** / Advertised Distance (AD) | Neighbor's own metric to the destination, as advertised to us |
| **Successor** | Next hop with the lowest FD. Installed in the routing table |
| **Feasible Successor (FS)** | Backup next hop that passes the **feasibility condition**. Stored in the topology table |
| **Feasibility condition** | A neighbor's **RD must be lower than the current FD** of the successor. This guarantees the backup path is loop-free |

**Why the feasibility condition?** If a neighbor's RD is lower than our FD, that neighbor's path to the destination cannot go through us (it would have to be at least our FD), so it is loop-free. No query or recalculation is needed when the successor fails: the FS takes over instantly.

---

## 6. Metric calculation

### Default K values
`K1 = 1 (bandwidth)`, `K3 = 1 (delay)`, `K2 = K4 = K5 = 0`. All neighbors must use the same values.

### Classic formula (with default K values)

```
Metric = 256 × ( (10,000,000 / lowest bandwidth in kbps) + (sum of delays in tens of microseconds) )
```

- **Bandwidth** = the **lowest** bandwidth along the path (the slowest link)
- **Delay** = the **sum** of the delays along the path

| Interface | Bandwidth | Delay |
|---|---|---|
| Serial (T1) | 1544 kbps | 20000 µs |
| FastEthernet | 100,000 kbps | 100 µs |
| GigabitEthernet | 1,000,000 kbps | 10 µs |
| 10 GigE | 10,000,000 kbps | 10 µs |
| Loopback | 8,000,000 kbps | 5000 µs |

### Worked example
Route to a loopback on a neighbor, over one FastEthernet link:
- Bandwidth: lowest = 100,000 kbps → 10,000,000 / 100,000 = **100**
- Delay: FastEthernet 100 µs + loopback 5000 µs = 5100 µs → **510** (units of 10 µs)
- Metric = 256 × (100 + 510) = **156,160**

### Wide metrics (named mode)
Classic metrics can't tell 10 Gbps from 100 Gbps links. Wide metrics (64-bit) fix that and are used automatically in named mode. Wide metric uses picoseconds for delay and scales bandwidth for very fast links.

### Changing the metric
- `bandwidth <kbps>` on the interface (affects the metric only, not actual speed)
- `delay <tens of microseconds>` on the interface (**preferred method**: doesn't affect other things like QoS or utilization)
- Don't change K values unless required

---

## 7. DUAL: Passive and Active states

| State | Meaning |
|---|---|
| **Passive (P)** | Route is stable, a successor is known. Normal and good |
| **Active (A)** | Successor lost and **no feasible successor** exists. Router sends **Queries** to neighbors and waits for Replies |

**Convergence process when the successor fails**
1. If a **feasible successor exists** → promoted immediately, route stays Passive (no queries, convergence in milliseconds)
2. If **no feasible successor** → route goes **Active**, queries are sent to all neighbors (except where split horizon applies)
3. Neighbors with a route reply; neighbors without one send queries onward
4. Once all replies arrive, the router chooses the new successor and returns to Passive

### Stuck in Active (SIA)
- Active timer = **3 minutes**. If a neighbor doesn't reply in time, the neighbor is reset
- Causes: poor links, overloaded routers, queries travelling too far in a big network
- **Prevention:** reduce query scope with **summarization** and **stub routers**. Newer IOS uses SIA-Query and SIA-Reply to keep slow-but-alive neighbors from being reset

---

## 8. EIGRP tables

| Table | Command | Contents |
|---|---|---|
| Neighbor table | `show ip eigrp neighbors` | Directly connected EIGRP routers |
| Topology table | `show ip eigrp topology` | Successors and feasible successors |
| All paths | `show ip eigrp topology all-links` | Every path, including those that fail the feasibility condition |
| Routing table | `show ip route eigrp` | Only the best (successor) routes |

Route codes: `D` = internal EIGRP (AD 90), `D EX` = external (AD 170), `D*` = default candidate. Summary routes to Null0 show AD 5.

---

## 9. Load balancing

### Equal cost
Up to 4 equal-cost paths by default (`maximum-paths 8` to change).

### Unequal cost
```
router eigrp 100
 variance 2
```
- A path is used if its **FD < variance × best FD**, **and** it is a **feasible successor** (it must satisfy the feasibility condition). Variance alone doesn't force unfeasible paths in.
- Traffic is shared in **proportion to the metrics** (the lower-metric path carries more traffic).
- Variance range: 1 to 128. Default 1 = equal cost only.

---

## 10. Scaling: summarization, stub and query scoping

### Manual summarization
Configured **per interface**, in any router (no area border needed):
```
interface g0/0
 ip summary-address eigrp 100 192.168.0.0 255.255.252.0
```
- Creates a summary route to **Null0 with AD 5** on the router that summarizes
- The summary uses the **lowest metric** of the component routes
- Benefits: smaller tables, fewer updates, and **queries stop at the summarizing router** (reduces SIA risk)
- **Auto-summary** (classful boundaries) is **off by default** in modern IOS. Old IOS had it on: always `no auto-summary` in labs

### Stub routing
A stub router tells its neighbors "don't query me".
```
router eigrp 100
 eigrp stub connected summary
```
| Option | Advertises |
|---|---|
| `connected` (default) | Connected networks |
| `summary` (default) | Summary routes |
| `static` | Static routes |
| `redistributed` | Redistributed routes |
| `receive-only` | Nothing (only receives) |

Use on branch/spoke routers so the hub never sends them queries and they don't become transit paths.

### Hub-and-spoke note
EIGRP has **split horizon** on by default: a router won't advertise a route out the interface it learned it from. On a **multipoint** hub interface (DMVPN, Frame Relay) this stops spokes learning each other's routes. Fix:
```
interface tunnel0
 no ip split-horizon eigrp 100
```

---

## 11. Default route

| Method | Notes |
|---|---|
| `redistribute static` | A static default shows as an **external** route (D EX, AD 170) |
| `ip default-network x.x.x.x` | Marks a classful network as the default candidate (legacy) |
| **Summary default** `ip summary-address eigrp 100 0.0.0.0 0.0.0.0` | Sends a default and **suppresses more-specific routes** on that interface. Recommended on hubs. Creates a local 0.0.0.0/0 to Null0 with **AD 5** |

⚠️ The Null0 default created by the summary has AD 5, which can override a dynamic default route learned elsewhere on that router. A **static** default (AD 1) still wins.

---

## 12. Redistribution

- EIGRP needs a **seed metric** when redistributing: bandwidth, delay, reliability, load, MTU. Without it, routes are not redistributed (except from another EIGRP AS or connected/static in some cases).
- Redistributed routes show as **D EX with AD 170**.

```
router eigrp 100
 redistribute ospf 1 metric 100000 10 255 1 1500
! (bandwidth in kbps, delay in tens of µs, reliability, load, MTU)

router ospf 1
 redistribute eigrp 100 subnets
```

Mutual redistribution at **two or more points** can cause loops or suboptimal routing: use route tags and route maps to stop routes being re-advertised back. (Between EIGRP processes with different AS numbers on the same router, metrics are carried over automatically.)

---

## 13. Named mode

Single configuration section for all address families, with all interface settings in one place and **wide metrics** by default.

```
router eigrp CORP
 address-family ipv4 unicast autonomous-system 100
  af-interface default
   passive-interface
  exit-af-interface
  af-interface g0/0
   no passive-interface
  exit-af-interface
  topology base
   variance 2
  exit-af-topology
  network 10.0.0.0 0.255.255.255
  eigrp router-id 1.1.1.1
 exit-address-family
```

| Classic mode | Named mode |
|---|---|
| `router eigrp 100` | `router eigrp NAME` + `address-family ... autonomous-system 100` |
| Settings under interfaces | Settings under `af-interface` |
| 32-bit metrics | **64-bit wide metrics** |
| `show ip eigrp ...` | Same commands plus `show eigrp address-family ipv4 ...` |

---

## 14. Authentication

### Classic mode (MD5)
```
key chain EIGRP-KEY
 key 1
  key-string MyStr0ngKey
interface g0/0
 ip authentication mode eigrp 100 md5
 ip authentication key-chain eigrp 100 EIGRP-KEY
```

### Named mode (HMAC-SHA-256, stronger)
```
router eigrp CORP
 address-family ipv4 unicast autonomous-system 100
  af-interface g0/0
   authentication mode hmac-sha-256 MyStr0ngKey
```
(Some IOS versions need the encryption type before the password: `hmac-sha-256 0 MyStr0ngKey`.)

If authentication mismatches, neighbors don't form.

---

## 15. Useful tuning

| Setting | Command | Note |
|---|---|---|
| Passive interface | `passive-interface g0/1` | Advertise the network but form no neighbors (user LANs) |
| Hello/Hold | `ip hello-interval eigrp 100 5` / `ip hold-time eigrp 100 15` | Don't need to match |
| Bandwidth used by EIGRP | `ip bandwidth-percent eigrp 100 50` | EIGRP uses max 50% of link bandwidth by default |
| Max paths | `maximum-paths 6` | Equal-cost paths |
| Router ID | `eigrp router-id 1.1.1.1` | Avoid duplicates |
| Fast failure detection | `bfd all-interfaces` | Sub-second neighbor failure |

---

## Key commands

### Basic configuration (classic mode)

```
router eigrp 100
 eigrp router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3         ! use wildcard masks; without one it's classful
 network 192.168.1.0 0.0.0.255
 network 1.1.1.1 0.0.0.0
 passive-interface Loopback1
 no auto-summary
```

### Verification

```
show ip eigrp neighbors              ! neighbors, hold time, uptime, SRTT, RTO
show ip eigrp neighbors detail       ! stub status, K values, version
show ip eigrp interfaces             ! which interfaces run EIGRP, peer count
show ip eigrp topology               ! P/A state, successors, FD/RD
show ip eigrp topology all-links     ! includes non-feasible paths
show ip eigrp topology 10.4.4.0/24   ! one prefix in detail (FD, RD, composite metric)
show ip eigrp traffic                ! packet counters (hellos, queries, replies)
show ip route eigrp                  ! EIGRP routes only
show ip protocols                    ! AS, K values, networks, variance, max paths
show eigrp address-family ipv4 neighbors     ! named mode
```

### Troubleshooting

```
debug eigrp packets                  ! hellos, updates, authentication errors
debug eigrp neighbors
debug ip eigrp notifications
clear ip eigrp neighbors             ! reset neighbors (disruptive)
```

---

## Troubleshooting checklist

**Neighbor issues:** see section 4.

**Route missing**
1. Is the network covered by a `network` statement on the advertising router?
2. Passive interface where a neighbor was expected?
3. Summary or distribute-list/prefix-list hiding it?
4. Stub router not advertising it (`eigrp stub` options)?
5. Split horizon on a hub-and-spoke interface?
6. Duplicate router ID (external routes dropped)?
7. Better AD from another source (OSPF 110 won't beat EIGRP 90, but a static route will)?

**Route flapping or stuck in Active**
1. `show ip eigrp topology active`: which neighbor hasn't replied?
2. Check link quality and CPU on that neighbor
3. Add summarization and stub routing to limit query scope

---

## Labs

All labs work in **CML**, **EVE-NG** or **Packet Tracer** (Cisco routers).

### Lab 1: Basic EIGRP and metric verification

**Topology**

<img width="1568" height="204" alt="lab1-topology" src="https://github.com/user-attachments/assets/b387cb76-6355-4bc1-8688-ddf141375b2d" />


| Device | Interface | IP address |
|---|---|---|
| R1 | g0/0 | 10.0.12.1/30 |
| R1 | Lo0 / Lo1 | 1.1.1.1/32 / 192.168.1.1/24 |
| R2 | g0/0 / g0/1 | 10.0.12.2/30 / 10.0.23.1/30 |
| R2 | Lo0 | 2.2.2.2/32 |
| R3 | g0/0 | 10.0.23.2/30 |
| R3 | Lo0 / Lo1 | 3.3.3.3/32 / 192.168.3.1/24 |

**Config (R1; repeat on R2 and R3 with their own networks)**
```
router eigrp 100
 eigrp router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3
 network 192.168.1.0 0.0.0.255
 network 1.1.1.1 0.0.0.0
 passive-interface Loopback1
 no auto-summary
```

**Verify**
- `show ip eigrp neighbors` on R2 shows both R1 and R3
- `show ip route eigrp` on R1 shows R3's LAN `192.168.3.0/24` as `D`
- `show ip eigrp topology 192.168.3.0/24` and note the **FD**
- Calculate the metric by hand with the formula (lowest bandwidth + sum of delays) and compare

**Break and fix**
- Change R3 to `router eigrp 200`: neighbor drops. Fix the AS number
- Make R2's g0/0 passive: neighbor to R1 drops
- Set a different `metric weights` on one router: neighbor fails with a K-value mismatch

### Lab 2: Feasible successor and unequal cost load balancing

**Topology**

<img width="1568" height="404" alt="lab2-topology" src="https://github.com/user-attachments/assets/49780b4b-9f97-4bf6-8bd0-66199a0bfd41" />


| Link | Subnet | Addresses |
|---|---|---|
| R1 – R2 | 10.0.12.0/30 | R1 .1, R2 .2 |
| R1 – R3 | 10.0.13.0/30 | R1 .1, R3 .2 |
| R2 – R4 | 10.0.24.0/30 | R2 .1, R4 .2 |
| R3 – R4 | 10.0.34.0/30 | R3 .1, R4 .2 |
| Destination | 10.4.4.0/24 | R4 Lo1 |

**Steps**
1. Run EIGRP AS 100 on all routers and advertise all networks (as in Lab 1)
2. On R1, check `show ip eigrp topology 10.4.4.0/24`. Both paths are equal cost, so both are successors
3. Make path B worse on R1's interface toward R3:
```
interface g0/1
 delay 30
```
4. Check the topology table again. Path A is the **successor**; path B is a **feasible successor** if its RD is lower than path A's FD
   (Example values: path A FD = 131,072; path B RD = 130,816 → 130,816 < 131,072 so B is feasible; path B FD ≈ 138,496. Your numbers may differ slightly.)
5. Test failover: shut R1 g0/0 and watch the route stay **Passive** and switch instantly to path B (no queries)
6. Restore the link, then enable unequal cost:
```
router eigrp 100
 variance 2
```
7. `show ip route 10.4.4.0` now shows **two paths** with different metrics and traffic share values
8. Compare with `show ip eigrp topology all-links`

**Learn:** DUAL, the feasibility condition, instant failover, and variance only working for feasible successors.

### Lab 3: Summarization, stub routing and default route (hub and spoke)

**Topology**

<img width="1076" height="732" alt="lab3-topology" src="https://github.com/user-attachments/assets/df58cced-5274-4459-addf-a31837a71c6d" />


| Device | Interface | IP address |
|---|---|---|
| R1 (hub) | g0/0 / g0/1 | 10.0.12.1/30 / 10.0.13.1/30 |
| R1 | Lo0 / server LAN | 1.1.1.1/32 / 172.16.1.1/24 |
| R2 | g0/0 | 10.0.12.2/30 |
| R2 | Lo10 – Lo13 | 192.168.0.1/24, 192.168.1.1/24, 192.168.2.1/24, 192.168.3.1/24 |
| R3 | g0/0 | 10.0.13.2/30 |
| R3 | Lo0 / LAN | 3.3.3.3/32 / 192.168.10.1/24 |

**Config highlights**
```
! R2: summarize its four /24s toward the hub
interface g0/0
 ip summary-address eigrp 100 192.168.0.0 255.255.252.0

! R3: make it a stub
router eigrp 100
 eigrp stub connected summary

! R1: send only a default route to the spokes
interface g0/0
 ip summary-address eigrp 100 0.0.0.0 0.0.0.0
interface g0/1
 ip summary-address eigrp 100 0.0.0.0 0.0.0.0
```

**Verify**
- On R1: `show ip route eigrp` shows **one** route `192.168.0.0/22` instead of four /24s
- On R2: `show ip route` shows `192.168.0.0/22 is a summary ... Null0` with **AD 5**
- On R1: `show ip eigrp neighbors detail` shows R3 as **Stub** (connected, summary)
- On R2 and R3: `show ip route` shows `D* 0.0.0.0/0` from R1 and no specific routes
- Shut one of R2's loopbacks: the summary stays, so no update is sent to the hub (stable)
- Try `debug eigrp packets query` and see that R1 never sends queries to the stub R3

**Learn:** summarization on any interface, AD 5 Null0 route, stub behavior, default route by summary.

### Lab 4: Named mode, authentication and redistribution with OSPF

**Topology**

<img width="1568" height="268" alt="lab4-topology" src="https://github.com/user-attachments/assets/e896901a-ba1a-42ac-b4e7-7a45dc502d56" />


| Device | Interface | IP address |
|---|---|---|
| R1 | g0/0 / Lo1 | 10.0.12.1/30 / 192.168.1.1/24 |
| R2 | g0/0 / g0/1 | 10.0.12.2/30 / 10.0.23.1/30 |
| R3 | g0/0 / Lo1 | 10.0.23.2/30 / 172.20.0.1/24 |

**Config**
```
! R1 and R2 (R2 shown): EIGRP named mode with SHA-256 authentication
router eigrp CORP
 address-family ipv4 unicast autonomous-system 100
  af-interface g0/0
   authentication mode hmac-sha-256 MyStr0ngKey
  exit-af-interface
  topology base
   redistribute ospf 1 metric 100000 10 255 1 1500
  exit-af-topology
  network 10.0.12.0 0.0.0.3
 exit-address-family

! R2: OSPF toward R3, and redistribute EIGRP into OSPF
router ospf 1
 network 10.0.23.0 0.0.0.3 area 0
 redistribute eigrp 100 subnets

! R3: OSPF only
router ospf 1
 network 10.0.23.0 0.0.0.3 area 0
 network 172.20.0.0 0.0.0.255 area 0
```
(On R1, use the same EIGRP block but without the `redistribute` line, and add `network 192.168.1.0 0.0.0.255` with `af-interface Loopback1` set to `passive-interface`.)

**Verify**
- `show eigrp address-family ipv4 neighbors` on R1 and R2
- Break the authentication (different key on R1): the neighbor drops. Fix it
- On R1: `show ip route 172.20.0.0` shows `D EX ... [170/...]`
- On R3: `show ip route 192.168.1.0` shows `O E2 ... [110/20]`
- Ping `172.20.0.1` from R1's loopback and check the return path works

**Learn:** named mode structure, SHA-256 authentication, seed metrics, D EX (AD 170) and O E2.

**Bonus labs**
- Enable `bfd all-interfaces` and compare failover time with the default 15 s hold time
- Use `delay` instead of `bandwidth` to steer a path, then see the effect on the metric
- IPv6 EIGRP with `address-family ipv6 unicast autonomous-system 100`
- Create an SIA situation (lab only) by blocking replies with an ACL and watch the 3 minute timer

---

## Interview questions

### Fundamentals

1. **What is EIGRP and why is it called an advanced distance-vector protocol?**
   It shares routes only with neighbors like a distance-vector protocol, but uses DUAL for loop-free fast convergence, keeps neighbor and topology tables, sends partial updates and uses reliable transport.

2. **What is the AD of EIGRP?**
   Internal 90, external 170, summary 5.

3. **Which protocol number and multicast address does EIGRP use?**
   IP protocol 88, multicast 224.0.0.10 (FF02::A for IPv6).

4. **What are the EIGRP packet types?**
   Hello, Update, Query, Reply, ACK.

5. **What is RTP in EIGRP?**
   Reliable Transport Protocol: provides sequenced, acknowledged delivery for Update, Query and Reply.

6. **What are the default Hello and Hold timers?**
   5 and 15 seconds (60 and 180 on slow multipoint links).

7. **What must match for EIGRP neighbors to form?**
   AS number, K values, authentication, and a common subnet, with the interface not passive. Timers don't have to match.

8. **EIGRP vs OSPF?**
   See the comparison table in section 2.

### DUAL and metric

9. **What is DUAL?**
   The algorithm that computes loop-free best paths and selects successors and feasible successors.

10. **Define successor, feasible successor, FD and RD.**
    See section 5.

11. **What is the feasibility condition?**
    A neighbor's reported distance must be lower than the feasible distance of the current successor.

12. **Why is a route in the topology table not always a feasible successor?**
    If its RD is not lower than the FD, it could be a loop, so it is kept out of the feasible successor set (visible with `all-links`).

13. **What is the EIGRP metric formula?**
    256 × (10,000,000 / lowest bandwidth in kbps + sum of delays in tens of microseconds), with default K values.

14. **Which K values are on by default?**
    K1 (bandwidth) and K3 (delay).

15. **Is it better to change bandwidth or delay to influence EIGRP paths?**
    Delay, because changing bandwidth also affects QoS, other protocols and EIGRP's bandwidth usage.

16. **What are wide metrics?**
    64-bit metrics in named mode that support very high speed links (more than 10 Gbps) and finer delay.

### Convergence and scaling

17. **What happens when the successor fails and a feasible successor exists?**
    The FS is promoted immediately. No queries and the route stays Passive.

18. **What if there is no feasible successor?**
    The route goes Active, Queries are sent, and the router waits for all Replies before choosing a new path.

19. **What is Stuck in Active and how do you prevent it?**
    A neighbor didn't reply to a Query within 3 minutes, so the neighbor is reset. Prevent with summarization, stub routers, good links and the SIA-Query mechanism.

20. **How do you limit query scope?**
    Summarization, EIGRP stub, distribute lists and a good hierarchy.

21. **What does `eigrp stub` do?**
    The router tells neighbors not to send it queries and limits what it advertises (connected and summary by default).

22. **How does EIGRP summarization differ from OSPF?**
    EIGRP summarizes per interface on any router; OSPF only on ABR/ASBR.

23. **Why does a summarizing router have a route to Null0 with AD 5?**
    It prevents loops: traffic for unknown addresses inside the summary is dropped instead of following a default route back.

24. **What is auto-summary?**
    Summarizing at classful boundaries. Off by default in modern IOS. Turn off with `no auto-summary` in old versions.

25. **Why do spokes not learn each other's routes in a DMVPN hub?**
    Split horizon on the hub's tunnel interface. Disable it with `no ip split-horizon eigrp 100`.

### Load balancing and policy

26. **Does EIGRP support unequal cost load balancing? How?**
    Yes, with `variance`. A path is used if its metric is less than variance × best metric **and** it is a feasible successor.

27. **Will variance 10 add every path?**
    No, only feasible successors. A path failing the feasibility condition is never used.

28. **How is traffic divided with unequal cost paths?**
    In proportion to the metrics (more traffic on the lower-metric path).

29. **What is the difference between D and D EX routes?**
    D is internal (AD 90); D EX is external, redistributed into EIGRP (AD 170).

30. **What do you need when redistributing into EIGRP?**
    A seed metric (bandwidth, delay, reliability, load, MTU), via `metric` or `default-metric`.

31. **How do you avoid loops with mutual redistribution?**
    Tag routes when redistributing and filter on the tag at the other redistribution point.

32. **How do you secure EIGRP?**
    MD5 key-chain authentication (classic) or HMAC-SHA-256 (named mode), passive interfaces on user LANs, and filtering.

33. **What is named mode?**
    A single hierarchical configuration for all address families with wide metrics and interface settings under `af-interface`.

### Scenario questions

34. **Two routers won't become EIGRP neighbors. What do you check?**
    Section 4 checklist: interface up, network statement, passive, AS, K values, authentication, subnet, ACL on protocol 88.

35. **Neighbors come up and go down every few minutes with "retry limit exceeded". Causes?**
    Reliable packets not acknowledged: link errors, MTU problems, congestion, or one-way multicast. Check `show ip eigrp neighbors` for retransmissions (Q count).

36. **Traffic uses one path even though two links exist. How do you make it use both?**
    Check if they are equal cost; if not, use variance, ensure the second path is a feasible successor, and tune delay if needed.

37. **A remote site's routes keep flapping and the hub gets SIA messages. What's your fix?**
    Make the remote a stub, summarize its networks toward the hub, and fix the underlying link.

38. **A redistributed route from OSPF doesn't appear in EIGRP. Why?**
    Missing seed metric, OSPF route not in the routing table, or a filter blocking it. Check `redistribute ospf 1 metric ...`.

39. **Two routers with the same router ID: what breaks?**
    External routes originated by the other router are ignored (loop prevention), so redistributed routes disappear.

40. **How would you design EIGRP for 200 branch sites?**
    Hub and spoke, branches as stubs, summarization at the hub (or default only), passive interfaces on LANs, named mode with authentication, BFD for fast failure detection, and `no split-horizon` on the multipoint hub if needed.

---

## My notes
Chetan Amminabhavi
