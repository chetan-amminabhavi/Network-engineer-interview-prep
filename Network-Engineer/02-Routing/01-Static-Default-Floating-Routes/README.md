# Static, Default and Floating Routes

## Concepts checklist

- [ ] How a router chooses a route (longest prefix, then AD, then metric)
- [ ] Static route syntax: next-hop vs exit interface vs both
- [ ] Recursive lookup
- [ ] Default route and gateway of last resort
- [ ] Administrative distance table
- [ ] Floating static route (backup)
- [ ] IP SLA and object tracking
- [ ] Null0 routes, summary and host routes
- [ ] Static load sharing (ECMP)
- [ ] IPv6 static routes
- [ ] Labs 1 to 4 completed

---

## 1. How a router chooses the route (very important)

When a packet arrives, the router decides in **this order**:

| Step | Rule | Example |
|---|---|---|
| 1 | **Longest prefix match** (most specific route) | `/24` beats `/16` |
| 2 | **Lowest administrative distance (AD)** between routes with the **same prefix and mask** | Static (1) beats OSPF (110) |
| 3 | **Lowest metric** within the same routing protocol | OSPF cost 20 beats 30 |

⚠️ **AD is only compared when the prefix length is the same.** A `/24` OSPF route (AD 110) beats a `/16` static route (AD 1) for a destination inside the /24, because longest prefix is checked first.

### Example
Routing table:
```
S    10.0.0.0/8      [1/0]   via 192.168.1.1
O    10.1.0.0/16     [110/20] via 192.168.2.1
D    10.1.1.0/24     [90/3072] via 192.168.3.1
S*   0.0.0.0/0       [1/0]   via 192.168.4.1
```
| Destination | Route used | Why |
|---|---|---|
| 10.1.1.5 | 10.1.1.0/24 (EIGRP) | Longest match (/24) |
| 10.1.2.5 | 10.1.0.0/16 (OSPF) | Longest match (/16) |
| 10.9.9.9 | 10.0.0.0/8 (static) | Longest match (/8) |
| 8.8.8.8 | 0.0.0.0/0 (default) | Nothing else matches |

---

## 2. Administrative distance table

Lower is more trusted.

| Source | AD |
|---|---|
| Connected interface | **0** |
| **Static route** | **1** |
| EIGRP summary | 5 |
| eBGP | 20 |
| EIGRP (internal) | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| EIGRP (external) | 170 |
| iBGP | 200 |
| Unknown / unusable | 255 |

A static route is trusted more than any dynamic protocol (unless you change its AD).

---

## 3. Static routes

### Syntax
```
ip route <prefix> <mask> {<next-hop-ip> | <exit-interface> | <exit-interface> <next-hop-ip>} [AD] [name <name>] [tag <n>] [permanent] [track <n>]
```

### Three ways to write a static route

| Type | Example | Notes |
|---|---|---|
| **Next-hop only** (recursive) | `ip route 192.168.3.0 255.255.255.0 10.0.12.2` | Router does a **recursive lookup** to find the exit interface for 10.0.12.2. **Good choice on Ethernet** |
| **Exit interface only** | `ip route 192.168.3.0 255.255.255.0 s0/0/0` | Fine on **point-to-point** links. On Ethernet, the router ARPs for **every destination** and relies on **Proxy ARP**, which is not recommended |
| **Fully specified** (both) | `ip route 192.168.3.0 255.255.255.0 g0/0 10.0.12.2` | Most precise. Best for multi-access links and avoids recursion |

Route with an exit interface only shows in `show ip route` as "**directly connected**" but the AD is still **1**.

### Recursive lookup
With a next-hop-only route, the router first finds the static route, then looks up the **next hop** in the routing table to find the exit interface. If the next hop isn't reachable, the static route is **not installed**.

### Useful options

| Option | Use |
|---|---|
| **AD number** at the end | Makes a **floating** static route (see section 5) |
| `permanent` | Keeps the route even if the interface goes down |
| `tag 100` | Label for filtering during redistribution |
| `name WEB-SERVER` | Description visible in the config |
| `track 1` | Install the route only while the tracked object is up |

### Special static routes

| Type | Example | Purpose |
|---|---|---|
| **Host route** | `ip route 8.8.8.8 255.255.255.255 203.0.113.1` | Route to a single address (/32) |
| **Summary route** | `ip route 192.168.0.0 255.255.252.0 10.0.12.2` | One route for several networks (saves routing table entries) |
| **Default route** | `ip route 0.0.0.0 0.0.0.0 203.0.113.1` | Matches everything not otherwise known |
| **Null0 (blackhole)** | `ip route 10.0.0.0 255.0.0.0 Null0` | Drops traffic. Used to prevent loops with summaries and to advertise a summary in BGP |

### When to use static routes
- Small networks and **stub networks** (one exit only)
- **Default route** toward an ISP
- **Backup** routes (floating)
- Routes that must never change (security) or when you don't want a routing protocol on a link
- Advertising a summary or specific route into BGP

### Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| No CPU or bandwidth used by a routing protocol | **Manual** work, doesn't scale |
| Predictable and simple to troubleshoot | **No automatic failover** (unless tracked) |
| Secure: no routing updates to attack | Easy to make mistakes (typos, loops) |
| Low memory | Every change must be repeated on each router |

---

## 4. Default route

A default route (`0.0.0.0/0`) matches every destination and is used when no more specific route exists. It is the **route of last resort**.

```
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```
It shows in the routing table as `S*` and in the header:
```
Gateway of last resort is 203.0.113.1 to network 0.0.0.0
S*    0.0.0.0/0 [1/0] via 203.0.113.1
```

### Ways to get a default route

| Method | Notes |
|---|---|
| **Static** `ip route 0.0.0.0 0.0.0.0 <next-hop>` | Most common at the network edge |
| **Dynamic** | OSPF/IS-IS `default-information originate`, EIGRP summary 0.0.0.0/0, BGP from ISP |
| **DHCP** | Gateway learned from the DHCP server on a client or an interface using `ip address dhcp` |
| `ip default-gateway <ip>` | Only for devices with **routing disabled** (Layer 2 switch management) |

**`ip default-gateway` vs `ip route 0.0.0.0 0.0.0.0`:** the first works only when `ip routing` is **off**. On a router or Layer 3 switch with routing enabled, use the second.

---

## 5. Floating static route (backup route)

A floating static route is a static route with an **administrative distance higher than the primary route**, so it **stays out of the routing table** until the primary route disappears.

```
ip route 0.0.0.0 0.0.0.0 203.0.113.1          ! primary, AD 1
ip route 0.0.0.0 0.0.0.0 198.51.100.1 250     ! backup (floating), AD 250
```

- AD must be **higher** than the primary's AD. If the primary is a dynamic route (for example OSPF 110), the floating route needs an AD **above 110**
- Common values: **5**, **200**, **250** (anything higher than the primary and below 255)
- When the primary route is removed, the floating route is installed. When the primary returns, the floating route is removed

### The big catch: when does the primary route disappear?
A static route is removed only when its **next hop becomes unreachable**, which usually means the **local interface goes down**.

If the failure is further away (for example, the **ISP router is down but your Ethernet link stays up**, or there is a **switch/media converter in between**), the static route stays in the table and traffic is **blackholed**. Fix this with **tracking**.

---

## 6. IP SLA and object tracking

IP SLA sends probes (ICMP) to a target. A **track object** follows the result, and the static route is tied to the track object.

```
ip sla 1
 icmp-echo 8.8.8.8 source-interface GigabitEthernet0/0
 frequency 5
ip sla schedule 1 life forever start-time now
!
track 1 ip sla 1 reachability
!
ip route 8.8.8.8 255.255.255.255 203.0.113.1       ! pin the probe target to the primary link
ip route 0.0.0.0 0.0.0.0 203.0.113.1 track 1       ! primary: installed only while track is Up
ip route 0.0.0.0 0.0.0.0 198.51.100.1 250          ! backup (floating)
```

**Why the host route for the probe target?** If the primary route is removed, the probe to 8.8.8.8 would follow the backup link and succeed, bringing the track back up and the primary route back in: it would **flap** forever. The pinned host route keeps the probe on the primary path only.

### Useful variations
| Need | Command |
|---|---|
| Add delay to avoid flapping | `track 1 ip sla 1 reachability` then `delay down 10 up 30` |
| Track interface state | `track 2 interface g0/0 line-protocol` |
| Track a route | `track 3 ip route 10.0.0.0/8 reachability` |
| Combine probes | `track 4 list boolean or` with several objects |

---

## 7. Load sharing with static routes

Two static routes to the **same prefix with the same AD** are **both installed** (equal cost multipath, ECMP).

```
ip route 192.168.2.0 255.255.255.0 10.0.12.2
ip route 192.168.2.0 255.255.255.0 10.0.21.2
```
- CEF load-shares **per destination** (per source/destination pair) by default. Traffic from one flow stays on one path (avoids reordering)
- Up to 4 equal paths by default (configurable with `maximum-paths`)
- To prefer one link and keep the other as backup instead, give the second route a higher AD

---

## 8. IPv6 static routes

```
ipv6 unicast-routing                                      ! must be on
ipv6 route 2001:db8:2::/64 2001:db8:12::2                 ! next hop (global)
ipv6 route ::/0 2001:db8:ffff::1                          ! default route
ipv6 route 2001:db8:3::/64 g0/0 fe80::2                   ! link-local next hop needs the interface
ipv6 route ::/0 2001:db8:bbbb::1 250                      ! floating
```
A **link-local** next hop must include the **exit interface**, because link-local addresses are only unique per link.

---

## Key commands

```
! Configure
ip route <prefix> <mask> <next-hop>
no ip route <prefix> <mask> <next-hop>      ! remove (must match exactly)

! Verify
show ip route                               ! full table; look for S and S*
show ip route static                        ! only static routes
show ip route 8.8.8.8                       ! which route would be used for this destination
show running-config | include ip route      ! static routes as configured
show ip route summary                       ! number of routes per source
show ip sla statistics                      ! probe results
show track                                  ! track object state
show ip cef 8.8.8.8                         ! forwarding decision
traceroute 8.8.8.8                          ! path check
show ipv6 route static                      ! IPv6
```

**Route codes:** `S` static, `S*` static default candidate, `C` connected, `L` local, `D` EIGRP, `O` OSPF, `B` BGP, `i` IS-IS.

---

## Troubleshooting checklist

**Static route is configured but not in the routing table**
1. **Next hop not reachable** (recursive lookup fails). Check `show ip route <next-hop>`
2. **Outgoing interface is down** or has no IP
3. A route with **lower AD** to the same prefix already exists (for example a dynamic route)
4. Typo in the prefix, mask or next hop (`show run | include ip route`)
5. `track` object is Down
6. Next hop is the router's own address

**Route is installed but traffic fails**
1. **Return route missing** on the remote router (most common!)
2. A **more specific route** (longer prefix) is sending the traffic elsewhere
3. Recursive loop or routing loop (`traceroute` shows the same hops repeating)
4. Exit-interface static route on Ethernet and **Proxy ARP** disabled on the neighbor
5. ACL or firewall blocking
6. Next hop is up on Layer 3 but the actual path beyond it is broken (use **IP SLA tracking**)

**Floating route not taking over**
1. Its AD is **not higher** than the primary's
2. Primary route is still installed because the next hop is still "reachable" (add tracking)
3. Floating route's own next hop is unreachable

---

## Labs

All labs work in **Packet Tracer**, **CML** or **EVE-NG**.

### Lab 1: Basic static routing and longest prefix match

**Topology**

<img width="1568" height="138" alt="lab1-topology" src="https://github.com/user-attachments/assets/244ce07c-c464-4a0b-bb2a-b32c734d07b0" />


| Device | Interface | IP address |
|---|---|---|
| R1 | g0/1 (LAN) / g0/0 | 192.168.1.1/24 / 10.0.12.1/30 |
| R2 | g0/0 / g0/1 | 10.0.12.2/30 / 10.0.23.1/30 |
| R3 | g0/0 / g0/1 (LAN) | 10.0.23.2/30 / 192.168.3.1/24 |

**Config**
```
! R1
ip route 10.0.23.0 255.255.255.252 10.0.12.2
ip route 192.168.3.0 255.255.255.0 10.0.12.2
! R2
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.3.0 255.255.255.0 10.0.23.2
! R3
ip route 10.0.12.0 255.255.255.252 10.0.23.1
ip route 192.168.1.0 255.255.255.0 10.0.23.1
```

**Verify**
- `show ip route static` on each router, then ping PC to PC across the three routers
- `traceroute 192.168.3.1` from R1 shows R2 then R3
- **Missing return route:** remove R3's route to 192.168.1.0 and ping from R1. The ping fails even though R1's route is correct (return path broken). Restore it
- **Longest prefix match:** on R1 add `ip route 192.168.0.0 255.255.252.0 10.0.12.2` (covers 192.168.0 – 192.168.3). Traffic to 192.168.1.x still uses the **connected /24**, and 192.168.3.x still uses the more specific /24 static, not the /22
- **Recursive lookup:** shut R1's g0/0. The static routes disappear from the table (next hop unreachable). Bring it back

### Lab 2: Default route to an ISP

**Topology**

<img width="1568" height="170" alt="lab2-topology" src="https://github.com/user-attachments/assets/59f1018f-fb24-4f85-a1d8-e257595bf015" />


| Device | Interface | IP address |
|---|---|---|
| R1 | g0/1 (LAN) / g0/0 | 192.168.1.1/24 / 203.0.113.2/30 |
| ISP | g0/0 / Lo0 | 203.0.113.1/30 / 8.8.8.8/32 |

**Config**
```
! R1: default route to the ISP
ip route 0.0.0.0 0.0.0.0 203.0.113.1

! ISP: return route to the customer LAN (the ISP needs to know how to reach it)
ip route 192.168.1.0 255.255.255.0 203.0.113.2
```

**Verify**
- `show ip route` on R1: `Gateway of last resort is 203.0.113.1` and an `S*` route
- Ping `8.8.8.8` from R1's LAN
- Replace the next hop with an exit interface and compare:
```
no ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 0.0.0.0 0.0.0.0 g0/0
```
  Then ping 8.8.8.8 and check `show ip arp`. The router now ARPs for **8.8.8.8 itself** (proxy ARP on the ISP answers). This is why next-hop (or fully specified) is better on Ethernet
- Use the fully specified form: `ip route 0.0.0.0 0.0.0.0 g0/0 203.0.113.1`
- Remove the default route and watch the ping to 8.8.8.8 fail with "Destination net unreachable"

### Lab 3: Floating static route with IP SLA tracking (dual ISP)

**Topology**

<img width="1456" height="444" alt="lab3-topology" src="https://github.com/user-attachments/assets/2c5d2487-bfa5-414c-b454-04e9292c99f0" />


| Device | Interface | IP address |
|---|---|---|
| R1 | g0/0 (to ISP-A) / g0/1 (to ISP-B) | 203.0.113.2/30 / 198.51.100.2/30 |
| R1 | LAN | 192.168.1.1/24 |
| ISP-A | g0/0 / Lo0 | 203.0.113.1/30 / 8.8.8.8/32 |
| ISP-B | g0/0 / Lo0 | 198.51.100.1/30 / 8.8.8.8/32 |

**Step 1: floating route only**
```
! R1
ip route 0.0.0.0 0.0.0.0 203.0.113.1          ! primary
ip route 0.0.0.0 0.0.0.0 198.51.100.1 250     ! backup
! ISP-A and ISP-B: return route to 192.168.1.0/24 via R1
```
- `show ip route` shows only the primary default. The backup is hidden
- Shut R1's g0/0 (or ISP-A's interface). The floating route appears. Bring it back and it disappears
- Now simulate an **upstream failure** instead: on ISP-A, `shutdown` its Lo0 (8.8.8.8). R1's interface stays up, the static route stays, and the ping to 8.8.8.8 **fails with no failover**. This is the problem tracking solves

**Step 2: add tracking**
```
ip sla 1
 icmp-echo 8.8.8.8 source-interface g0/0
 frequency 5
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability
!
ip route 8.8.8.8 255.255.255.255 203.0.113.1
no ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 0.0.0.0 0.0.0.0 203.0.113.1 track 1
```

**Verify**
- `show track` shows `Reachability is Up`
- Shut ISP-A's Lo0: after a few seconds `show track` goes **Down**, the primary route is removed, and the floating route to ISP-B is installed
- Ping `8.8.8.8` from the LAN now works via ISP-B
- Restore ISP-A's Lo0: the primary returns
- Remove the host route `8.8.8.8/32` and observe the **flapping** described in section 6

**Learn:** AD for backups, why the next hop alone is not enough, IP SLA and tracking, avoiding flaps.

### Lab 4: Static load sharing, Null0 and IPv6

**Topology**

<img width="1568" height="260" alt="lab4-topology" src="https://github.com/user-attachments/assets/472d8fa3-eb6d-465d-93ee-9943ee69811a" />


| Device | Interface | IP address |
|---|---|---|
| R1 | g0/0 / g0/1 / LAN | 10.0.12.1/30 / 10.0.21.1/30 / 192.168.1.1/24 |
| R2 | g0/0 / g0/1 / LAN | 10.0.12.2/30 / 10.0.21.2/30 / 192.168.2.1/24 |

**Config**
```
! R1: two equal static routes
ip route 192.168.2.0 255.255.255.0 10.0.12.2
ip route 192.168.2.0 255.255.255.0 10.0.21.2
! R2: return routes
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.1.0 255.255.255.0 10.0.21.1
```

**Verify**
- `show ip route 192.168.2.0` shows **two** next hops with traffic share counts
- `traceroute` to several different addresses in 192.168.2.0/24 and see both paths used (per-destination load sharing)
- Make link B a backup instead: give the second route AD 5 on both routers, then shut link A and watch the failover
- **Null0 and summary:** on R2, add `ip route 192.168.0.0 255.255.0.0 Null0`. Traffic to unknown addresses in 192.168.x.x is dropped, while more specific routes still work (longest prefix match)
- **IPv6:** add `2001:db8:12::/64` between R1 and R2 with `ipv6 unicast-routing`, then `ipv6 route 2001:db8:2::/64 2001:db8:12::2` on R1 and test with ping

**Bonus labs**
- Static route with `permanent` and shut the interface to see the route stay
- A recursive loop: point two routers' default routes at each other and watch the TTL expire in `traceroute`
- Use `tag` on a static route and redistribute only that tag into OSPF (preview of the redistribution topic)

---

## Interview questions

### Fundamentals

1. **What is a static route and when would you use one?**
   A manually configured route. Used in small networks, stub networks, default routes to an ISP, backup routes and where you don't want a routing protocol.

2. **What is the default AD of a static route?**
   1 (connected is 0).

3. **How does a router choose between multiple routes to the same destination?**
   Longest prefix match first, then lowest AD, then lowest metric.

4. **A /16 static route (AD 1) and a /24 OSPF route (AD 110) both match a destination. Which is used?**
   The /24 OSPF route. Longest prefix match is checked before AD.

5. **What is a default route and how is it shown?**
   `0.0.0.0/0`, the route of last resort. Shown as `S*` in the table with "Gateway of last resort" in the header.

6. **What is the difference between `ip default-gateway` and `ip route 0.0.0.0 0.0.0.0`?**
   `ip default-gateway` is used only when IP routing is disabled (L2 switch). With routing on, use the static default route.

7. **Next-hop vs exit interface in a static route?**
   Next hop needs a recursive lookup; exit interface only is fine on point-to-point links but on Ethernet makes the router ARP for every destination (needs Proxy ARP). Best on Ethernet: next hop or both.

8. **What is a recursive static route?**
   One whose next hop must itself be resolved through the routing table to find the exit interface.

9. **Static route is configured but missing from the table. Why?**
   Next hop unreachable, exit interface down, a lower AD route exists for the same prefix, a typo, or a tracked object is down.

10. **Why would a static route pointing to an exit interface show as "directly connected"?**
    The router treats the destination as reachable on that interface, but its AD is still 1.

### Floating routes and tracking

11. **What is a floating static route?**
    A static route with a higher AD than the primary route, so it only appears when the primary route is gone.

12. **What AD should you choose for a floating static route?**
    Higher than the primary's AD (for example 250, or above 110 if the primary is OSPF).

13. **Will a floating route take over if the ISP router fails but your link stays up?**
    No. The primary route stays in the table because the next hop's interface is up. You need IP SLA tracking.

14. **How do you make a static route depend on reachability?**
    Create an IP SLA probe, a track object, and add `track <n>` to the static route.

15. **Why add a host route for the probe target?**
    So the probe keeps going out the primary link. Otherwise, after failover the probe would succeed via the backup and cause flapping.

16. **How do you prevent flapping with tracking?**
    Use `delay down` / `delay up` on the track object and a pinned probe route.

17. **How would you build dual-ISP failover without BGP?**
    Primary default route with IP SLA tracking and a floating default route to the backup ISP.

### Design and special routes

18. **What is a Null0 route used for?**
    To discard traffic. It prevents routing loops for summaries and lets you advertise a summary (for example into BGP).

19. **What does the `permanent` keyword do?**
    Keeps the static route in the table even if the outgoing interface goes down.

20. **How do you do load sharing with static routes?**
    Configure two or more static routes to the same prefix with the same AD.

21. **Is static load sharing per-packet or per-destination?**
    Per-destination (flow-based) by default with CEF.

22. **How do you make two static routes primary and backup instead?**
    Give the backup a higher AD.

23. **What is a host route and when would you use it?**
    A /32 static route to one address. Used to pin traffic or probes to a specific path.

24. **How do you advertise static routes into a dynamic protocol?**
    With `redistribute static` (and `tag` or a route map to control which ones).

25. **Why use summary static routes?**
    Fewer entries in the routing table and fewer routes to manage. Be careful with Null0 to avoid black holes.

26. **What do you need for IPv6 static routes to work?**
    `ipv6 unicast-routing`. A link-local next hop must also include the exit interface.

### Scenarios

27. **Ping works from A to B but not back. What is the first thing you check?**
    The return route on the remote router.

28. **Two ISPs: primary fails upstream but users are offline. What do you check?**
    Whether the primary default route is still installed. Add IP SLA tracking to remove it.

29. **A traceroute shows the same two routers repeating. What happened?**
    A routing loop, often from two static routes pointing at each other. Fix the next hops or add a Null0 summary.

30. **A user can't reach one subnet but can reach others in the same /16. What can cause it?**
    A more specific route (longer prefix) pointing to the wrong place, or a missing specific route with the /16 sending traffic the wrong way.

31. **Which would you use for a branch with one WAN link: default route or a routing protocol?**
    A default route. It's a stub network, so it is simpler and uses no routing protocol resources.

32. **You configured a static route with AD 5 as a backup for an OSPF route, but traffic always uses the static route. Why?**
    AD 5 is lower than OSPF's 110, so the static route is preferred all the time and OSPF is never used. A floating route must have an AD **higher** than the primary's (for example 120 or 250).

---

## My notes

Chetan Amminabhavi
