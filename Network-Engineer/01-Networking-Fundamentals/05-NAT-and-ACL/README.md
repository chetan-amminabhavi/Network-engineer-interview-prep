# NAT and ACL

## Concepts checklist

- [ ] Why NAT exists (private vs public addresses)
- [ ] NAT terms: inside/outside, local/global
- [ ] Static NAT, Dynamic NAT, PAT (overload)
- [ ] NAT configuration and verification
- [ ] Order of operations (NAT vs ACL vs routing)
- [ ] ACL basics: permit/deny, top-down, implicit deny
- [ ] Standard vs extended vs named ACLs
- [ ] Wildcard masks
- [ ] ACL placement and direction
- [ ] ACL for VTY, time-based and other uses
- [ ] Troubleshooting NAT and ACLs
- [ ] Labs 1 to 4 completed

---

## In simple words (read this first)

| | NAT | ACL |
|---|---|---|
| Office story | The company has **one public phone number**, but 200 employees with **internal extensions**. The **receptionist** translates internal extensions to the public number for outside calls and routes replies back | A **security guard at the gate** with a **list**: "Allow these people, block those people". He reads the list **from top to bottom** and stops at the first match |
| Technical job | **Translates private IP addresses to public ones** so many devices can share few public IPs | **Permits or denies traffic** based on IP, protocol and port |

**Why NAT?** IPv4 addresses ran out. Home and company networks use **private addresses** (10.x, 172.16.x, 192.168.x) which **cannot go on the internet**. NAT swaps them for a public address when the traffic leaves.

**Why ACL?** To **control who can talk to whom** (security), to **limit management access**, and to **select traffic** for NAT, QoS, VPN and route filters.

**One-line summary:** NAT = translate addresses. ACL = allow or block traffic.

---

# Part 1: NAT (Network Address Translation)

## 1. NAT terminology (the most confusing part, learn this table)

NAT uses four names for addresses. Think from the **inside network** view.

| Term | Meaning | Simple example |
|---|---|---|
| **Inside local** | The **private** IP of the inside host, as seen **inside** | 192.168.1.10 |
| **Inside global** | The **public** IP that represents the inside host to the **outside** world | 203.0.113.3 |
| **Outside local** | The outside host's IP as seen from the **inside** (normally the same as outside global) | 8.8.8.8 |
| **Outside global** | The outside host's real public IP | 8.8.8.8 |

**Trick:** *Local* = how it looks **inside** my network. *Global* = how it looks on the **internet**. *Inside* = my hosts. *Outside* = their hosts.

In 99% of cases only the **inside local** and **inside global** change.

### Interface roles
```
interface g0/0
 ip nat inside        ! faces the private LAN
interface g0/1
 ip nat outside       ! faces the ISP / internet
```

---

## 2. Types of NAT

| Type | Mapping | Use |
|---|---|---|
| **Static NAT** | **One private ↔ one public**, permanent | Servers that must be reachable from the internet (web, mail) |
| **Dynamic NAT** | Private IPs ↔ a **pool** of public IPs, **first come first served**, temporary | Rare today (needs many public IPs) |
| **PAT / NAT overload** | **Many private ↔ one public IP**, using **different port numbers** | **Normal internet access for everyone** (home routers, offices) |

### How PAT works (simple)
Three PCs open websites at once through one public IP `203.0.113.2`:

| Inside local (private) | Inside global (public) after PAT |
|---|---|
| 192.168.1.11:50001 | 203.0.113.2:**50001** |
| 192.168.1.12:50001 | 203.0.113.2:**1024** |
| 192.168.1.13:51000 | 203.0.113.2:**51000** |

The router remembers which **port** belongs to which PC, so replies return to the correct PC. About **65,000 ports** per public IP (so up to ~64k simultaneous connections per IP).

---

## 3. NAT configuration

### 3.1 Static NAT
```
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside
!
ip nat inside source static 192.168.1.10 203.0.113.3
```
Static **port forwarding** (PAT-style static, many servers behind one IP):
```
ip nat inside source static tcp 192.168.1.10 80 203.0.113.2 80
ip nat inside source static tcp 192.168.1.20 443 203.0.113.2 8443
```

### 3.2 Dynamic NAT (pool)
```
access-list 1 permit 192.168.1.0 0.0.0.255          ! who may be translated
ip nat pool PUBLIC 203.0.113.3 203.0.113.4 netmask 255.255.255.248
ip nat inside source list 1 pool PUBLIC
```
If the pool is **exhausted**, new users get no translation until one times out.

### 3.3 PAT (overload) with the interface IP (most common)
```
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface g0/1 overload
```
PAT with a pool:
```
ip nat inside source list 1 pool PUBLIC overload
```

### Default route to the ISP (needed for it to work)
```
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

### Verification
```
show ip nat translations              ! the live translation table
show ip nat translations verbose
show ip nat statistics                ! hits, misses, pool usage, interfaces
clear ip nat translation *            ! clear dynamic entries
debug ip nat                          ! carefully (lab only)
show access-lists
```
Example output:
```
Pro  Inside global       Inside local       Outside local     Outside global
tcp  203.0.113.2:50001   192.168.1.11:50001 8.8.8.8:80        8.8.8.8:80
```

### NAT timeouts (defaults)
| Item | Timeout |
|---|---|
| Dynamic translations | 24 hours |
| TCP | 24 hours (established), 1 minute (SYN) |
| UDP | 5 minutes |
| DNS | 1 minute |
| ICMP | 1 minute |

---

## 4. NAT, ACL and routing: order of operations

This is a favorite interview question.

| Direction | Order |
|---|---|
| **Inside → Outside** | 1. **Inbound ACL** (on the inside interface) → 2. **Routing** → 3. **NAT** (inside local to inside global) → 4. **Outbound ACL** |
| **Outside → Inside** | 1. **Inbound ACL** (on the outside interface) → 2. **NAT** (inside global to inside local) → 3. **Routing** → 4. **Outbound ACL** |

**Consequence:** on the **outside interface inbound** ACL you must match the **public (inside global) address** (because NAT hasn't happened yet). On the inside interface inbound ACL, you use the **private (inside local)** addresses.

---

## 5. NAT advantages, disadvantages, and special cases

| Advantages | Disadvantages |
|---|---|
| Saves public IPv4 addresses | **Breaks end-to-end connectivity** (inbound connections need static NAT/port forwarding) |
| Hides the internal network design | Adds **delay** and CPU load |
| Easy renumbering of inside networks | **Troubleshooting is harder** (logs show the NAT IP) |
| | Some protocols break (IPsec AH, embedded IP in payload: FTP active, SIP, H.323) and need **ALG** helpers |

- **Twice NAT:** both source and destination are translated (overlapping networks after a merger)
- **NAT on a firewall:** most firewalls (Palo Alto, FortiGate, ASA) do NAT in policies; the same ideas apply (source NAT, destination NAT, port forwarding)
- **Hairpin NAT (NAT loopback):** an inside user reaches an inside server using its **public** address
- **NAT and VPN:** use **NAT-T** (UDP 4500) so IPsec passes through NAT; add a **NAT exemption** so VPN traffic is not translated
- **CGNAT:** the ISP does NAT too (100.64.0.0/10)
- **IPv6:** NAT is not needed (NAT66/NPTv6 exist but are rare)

---

# Part 2: ACL (Access Control List)

## 6. What is an ACL?

An ordered list of **permit** and **deny** rules that a router/switch/firewall applies to traffic.

### Key rules (memorize)
1. **Processed top to bottom.** The **first match wins**; the rest is ignored
2. There is an invisible **implicit deny any** at the **end**. If nothing matches, the packet is **dropped**. **Every ACL needs at least one permit**
3. **One ACL per interface, per direction (in/out), per protocol (IPv4/IPv6)**
4. An ACL does **nothing** until applied to an interface (or a line, a NAT command, a route-map...)
5. ACLs **don't filter traffic that the router itself generates** (when applied to an interface outbound)
6. Put **specific rules first**, general rules later
7. **Inbound** = packets entering the interface (filtered **before** routing). **Outbound** = packets leaving (filtered **after** routing)

---

## 7. Types of ACLs

| Type | Number range | Matches on | Notes |
|---|---|---|---|
| **Standard** | **1 to 99**, 1300 to 1999 | **Source IP only** | Place **close to the destination** |
| **Extended** | **100 to 199**, 2000 to 2699 | Source, destination, **protocol, ports** | Place **close to the source** |
| **Named** | Names (standard or extended) | Same | **Preferred**: readable, and you can edit lines by sequence number |
| Reflexive / Time-based / Dynamic / CBAC / Zone-based firewall | | | Advanced types |

### Standard ACL
```
access-list 10 permit 192.168.1.0 0.0.0.255
access-list 10 deny 192.168.2.5
access-list 10 permit any
interface g0/1
 ip access-group 10 out
```

### Extended ACL
```
access-list 100 permit tcp 192.168.1.0 0.0.0.255 host 10.0.0.10 eq 80
access-list 100 permit tcp 192.168.1.0 0.0.0.255 host 10.0.0.10 eq 443
access-list 100 permit icmp any any
access-list 100 deny ip any any log
interface g0/0
 ip access-group 100 in
```
**Syntax:** `permit|deny  protocol  source  [source-port]  destination  [dest-port]  [options]`

Port operators: `eq` (equal), `neq`, `gt`, `lt`, `range 20 21`. Protocols: `ip`, `tcp`, `udp`, `icmp`, `ospf`, `eigrp`, `gre`, `esp`...

### Named ACL (recommended)
```
ip access-list extended USERS-IN
 10 permit tcp 192.168.10.0 0.0.0.255 host 10.0.0.10 eq 443
 20 permit udp 192.168.10.0 0.0.0.255 host 8.8.8.8 eq 53
 30 permit icmp 192.168.10.0 0.0.0.255 any
 40 deny   ip any any log
interface g0/0
 ip access-group USERS-IN in
```
**Edit a named ACL:** add a line with a sequence number between others (`15 permit ...`), delete a single line with `no 20`. Resequence: `ip access-list resequence USERS-IN 10 10`.

With numbered ACLs on modern IOS you can also edit through `ip access-list extended 100`.

---

## 8. Wildcard masks (inverse masks)

ACLs use **wildcard masks** (not subnet masks).
- **0 = must match** this bit
- **1 = don't care** (any value)

**Easy way: wildcard = 255.255.255.255 − subnet mask**

| Subnet mask | Wildcard |
|---|---|
| 255.255.255.0 (/24) | 0.0.0.255 |
| 255.255.255.192 (/26) | 0.0.0.63 |
| 255.255.255.240 (/28) | 0.0.0.15 |
| 255.255.0.0 (/16) | 0.0.255.255 |
| 255.255.255.255 (/32) | 0.0.0.0 |
| 0.0.0.0 (/0) | 255.255.255.255 |

### Shortcuts
| Instead of | Write |
|---|---|
| `192.168.1.10 0.0.0.0` | `host 192.168.1.10` |
| `0.0.0.0 255.255.255.255` | `any` |

### Examples
| Want to match | Address + wildcard |
|---|---|
| The subnet 192.168.1.0/24 | `192.168.1.0 0.0.0.255` |
| The subnet 192.168.1.64/27 (.64 to .95) | `192.168.1.64 0.0.0.31` |
| 10.1.4.0/22 (10.1.4.0 to 10.1.7.255) | `10.1.4.0 0.0.3.255` |
| All **even** hosts in 192.168.1.0/24 | `192.168.1.0 0.0.0.254` (advanced) |
| Any address in 172.16.0.0/12 | `172.16.0.0 0.15.255.255` |

---

## 9. Placement and direction

| Rule | Why |
|---|---|
| **Standard ACL → close to the destination** | It only sees the source, so placing it near the source would block that source from **everything** |
| **Extended ACL → close to the source** | It's specific, so you drop unwanted traffic **early** and save bandwidth |
| **Inbound vs outbound** | Inbound saves router CPU (dropped before routing). Use inbound where possible |

### Reading direction
Stand **inside the router**. Traffic coming **into** the interface = **in**; traffic leaving = **out**.

### Common ACL uses
| Use | How |
|---|---|
| Filter traffic between networks | `ip access-group` |
| **Secure management access (VTY)** | `access-class` on the VTY lines |
| Select traffic for **NAT** | `ip nat inside source list` |
| Select routes (with route-maps/distribute-lists) | `match ip address` |
| Match traffic for **VPN, QoS, PBR** | Called from the policy |
| Block spoofed/private addresses from the internet | Anti-spoofing ACL on the outside interface |
| Restrict SNMP | `snmp-server community X RO 10` |
| Limit access to an HTTP server | `ip http access-class` |

### Securing the VTY lines
```
ip access-list standard VTY-ONLY
 permit 192.168.20.0 0.0.0.255
line vty 0 15
 access-class VTY-ONLY in
 transport input ssh
```

### The `established` keyword (stateless return traffic)
```
permit tcp any 192.168.1.0 0.0.0.255 established   ! TCP with the ACK/RST bit
```
This allows return traffic of connections started inside, but it's not truly stateful (a stateful firewall is better).

### Time-based ACL
```
time-range WORKHOURS
 periodic weekdays 9:00 to 18:00
ip access-list extended GUEST-IN
 permit tcp 192.168.30.0 0.0.0.255 any eq 80 time-range WORKHOURS
```

### Logging and checking hits
```
deny ip any any log            ! logs to syslog (use carefully; high volume)
show access-lists               ! shows matches (counters) per line
clear access-list counters
show ip interface g0/0 | include access list
```

### ACL vs firewall
| ACL (router) | Stateful firewall |
|---|---|
| Stateless: checks every packet | Tracks connections |
| Needs rules both ways (or `established`) | Return traffic is automatic |
| Layer 3 and 4 only | Up to Layer 7 (NGFW) |

---

## Key commands

```
! NAT
show ip nat translations
show ip nat statistics
clear ip nat translation *
show running-config | section nat
show ip interface brief

! ACL
show access-lists
show ip access-lists USERS-IN
show ip interface g0/0 | include access
show running-config | section access-list
show logging | include %SEC-6-IPACCESSLOGP
```

### Troubleshooting NAT
| Symptom | Likely cause | Fix |
|---|---|---|
| No translation entries | `ip nat inside/outside` missing or reversed, ACL doesn't match the source, traffic not entering the inside interface | Check `show ip nat statistics` (interfaces, hits and misses) |
| Hits but no internet | Missing default route, ISP doesn't route back, wrong public IP | `show ip route`, `traceroute` |
| Some users work, some don't | Pool exhausted (dynamic NAT), ACL covers only part of the LAN | `show ip nat statistics` (pool usage) |
| Outside can't reach the server | Missing static NAT, ACL on the outside interface blocking the **public** IP, no route to the public IP | Check static entry and ACL |
| Inside users can't reach their own server via the public IP | Hairpin NAT is missing | Use the private IP or hairpin NAT |
| VPN/IPsec fails through NAT | NAT-T disabled, NAT applied to VPN traffic | Enable NAT-T, add a NAT exemption |
| Port exhaustion (PAT) | One host creating thousands of connections | Add a second public IP to the pool, find the source |

### Troubleshooting ACL
| Symptom | Likely cause |
|---|---|
| Everything blocked after applying an ACL | Missing `permit` (implicit deny), or applied in the wrong direction |
| ACL doesn't block anything | Rule order (a broader permit earlier), wrong wildcard mask, applied to the wrong interface/direction, or traffic doesn't pass that interface |
| Return traffic blocked | Stateless ACL needs the reverse rule or `established` |
| Can't SSH to the router after VTY ACL | Your source isn't permitted. Keep a console connection, or use `reload in 5` as a safety net |
| Ping works, web doesn't (or the opposite) | Extended ACL port/protocol mismatch |
| Counters stay at 0 | No matching traffic: check the direction, source/destination, wildcard |

**Safe change technique:** use `reload in 10` before a risky ACL change (and `reload cancel` when done), or apply the ACL during a maintenance window with console access.

---

## Labs

All labs work in **Packet Tracer**, **CML** or **EVE-NG**. (If you have your own NAT lab, reuse it for Labs 1 to 3.)

### Lab 1: Static NAT for a server

**Topology**

<img width="1568" height="272" alt="lab1-topology" src="https://github.com/user-attachments/assets/91907059-a10c-4e04-b615-bfc8fe28488e" />


| Device | Interface | IP |
|---|---|---|
| Web server | NIC | 192.168.1.10/24 (gateway 192.168.1.1) |
| R1 | Gi0/0 (inside) | 192.168.1.1/24 |
| R1 | Gi0/1 (outside) | 203.0.113.2/29 |
| ISP | Gi0/0 / Lo0 | 203.0.113.1/29 / 8.8.8.8/32 |

**Config (R1)**
```
interface g0/0
 ip address 192.168.1.1 255.255.255.0
 ip nat inside
 no shutdown
interface g0/1
 ip address 203.0.113.2 255.255.255.248
 ip nat outside
 no shutdown
ip nat inside source static 192.168.1.10 203.0.113.3
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```
(203.0.113.3 is inside the connected /29 outside link, so the ISP can ARP for it directly and needs no extra route.)

**Verify**
- From the ISP: `ping 203.0.113.3` works and reaches the server
- `show ip nat translations` shows the static entry (inside global 203.0.113.3 ↔ inside local 192.168.1.10)
- From the server: `ping 8.8.8.8` shows the source as 203.0.113.3 on the ISP

**Experiments**
- Replace with **port forwarding**: `ip nat inside source static tcp 192.168.1.10 80 203.0.113.2 80`
- Put an ACL on Gi0/1 inbound and see that it must match the **public** IP (203.0.113.3)

### Lab 2: Dynamic NAT with a pool

**Topology**

<img width="1568" height="358" alt="lab2-topology" src="https://github.com/user-attachments/assets/67da55dc-1628-45b5-bce4-eba3b4048aec" />


**Config (R1)**
```
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat pool PUBLIC 203.0.113.3 203.0.113.4 netmask 255.255.255.248
ip nat inside source list 1 pool PUBLIC
! inside/outside interfaces as in Lab 1
```
**Steps**
1. Ping 8.8.8.8 from PC1 and PC2: each gets a public IP (`show ip nat translations`)
2. Add a **third PC** and ping: it fails because the pool (2 addresses) is exhausted. `show ip nat statistics` shows misses
3. `clear ip nat translation *` and retry: the third PC can get an address now
4. Note that translations expire after the timeout

**Learn:** dynamic NAT is one-to-one, temporary, and limited by the pool size. That's why PAT is used.

### Lab 3: PAT (overload), the real-world setup

**Topology**

<img width="1568" height="472" alt="lab3-topology" src="https://github.com/user-attachments/assets/2844f751-cf96-437b-92e4-1a0bb4706feb" />


**Config (R1)**
```
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface g0/1 overload
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```
**Steps**
1. Ping/telnet 8.8.8.8 from all 3 PCs
2. `show ip nat translations`: all use `203.0.113.2` with different ports
3. `show ip nat statistics`
4. Remove `overload` and see only one PC works at a time
5. Add static port forwarding to publish one inside server on the same public IP
6. Capture on the outside link: all packets show the source 203.0.113.2

**Learn:** PAT mapping by port, inside local/global in the table, why PAT lets thousands of users share one IP.

### Lab 4: ACLs (standard, extended, VTY)

**Topology**

<img width="1568" height="434" alt="lab4-topology" src="https://github.com/user-attachments/assets/67cf0f8f-a5a2-48eb-aae8-8507424f1186" />


| Device | IP |
|---|---|
| Users LAN | 192.168.10.0/24 (Gi0/0 = .1) |
| Admin PC | 192.168.20.10/24 (Gi0/2 = 192.168.20.1) |
| Server | 10.0.0.10/24 (Gi0/1 = 10.0.0.1) |

**Goals**
1. Users can reach the server only on web (80/443) and ping
2. Everything else from users to the server is denied
3. Only the admin network can SSH to the router

**Config (R1)**
```
ip access-list extended USERS-IN
 10 permit tcp 192.168.10.0 0.0.0.255 host 10.0.0.10 eq 80
 20 permit tcp 192.168.10.0 0.0.0.255 host 10.0.0.10 eq 443
 30 permit icmp 192.168.10.0 0.0.0.255 host 10.0.0.10
 40 deny   ip 192.168.10.0 0.0.0.255 host 10.0.0.10 log
 50 permit ip any any                      ! don't break everything else
interface g0/0
 ip access-group USERS-IN in
!
ip access-list standard VTY-ONLY
 permit 192.168.20.0 0.0.0.255
line vty 0 4
 access-class VTY-ONLY in
 transport input ssh
```
**Steps**
1. From a user PC: browse the server (works), ping (works), `telnet 10.0.0.10 22` (fails)
2. `show access-lists`: counters increase on lines 10, 30, 40
3. SSH to R1 from the Admin PC (works) and from a user PC (refused)
4. Insert a rule: `15 permit udp 192.168.10.0 0.0.0.255 host 10.0.0.10 eq 53`. Delete a rule with `no 30`
5. Move line 50 to the top by mistake and see everything permitted (**order matters**)
6. Remove line 50 and see what the implicit deny blocks

**Bonus labs**
- A **standard ACL** to block one host from a network, placed near the destination
- **Time-based** ACL for guests
- Combine **NAT + ACL**: filter on the outside interface using the public IP and explain the order of operations
- Use `reload in 10` as a safety net during an ACL change
- IPv6 ACLs (`ipv6 access-list`, `ipv6 traffic-filter`)

---

## Interview questions

### NAT

1. **What is NAT and why is it used?**
   Translating private IP addresses to public ones so multiple devices can share limited public IPv4 addresses and hide the internal addressing.

2. **Name the types of NAT.**
   Static, dynamic, and PAT (NAT overload).

3. **What is PAT?**
   Port Address Translation: many inside hosts share one public IP, distinguished by unique source ports.

4. **Static vs dynamic NAT?**
   Static is a permanent one-to-one mapping (for servers). Dynamic maps inside hosts to a pool of public addresses on a first-come basis, temporarily.

5. **Explain inside local, inside global, outside local, outside global.**
   Inside local: private IP of an inside host. Inside global: public IP representing it. Outside global: the real IP of the outside host. Outside local: the outside host's address as seen inside (normally equal to outside global).

6. **Which command configures PAT using the outside interface IP?**
   `ip nat inside source list 1 interface g0/1 overload`.

7. **What do `ip nat inside` and `ip nat outside` do?**
   They mark which interface faces the private network and which faces the public one.

8. **How do you check NAT translations?**
   `show ip nat translations` and `show ip nat statistics`.

9. **How do you let internet users reach an internal web server?**
   Static NAT or port forwarding mapping the public IP/port to the server, plus a permitting ACL/firewall rule.

10. **How many connections can PAT handle per public IP?**
    About 64,000 (ports 1024 to 65535) per IP per protocol/destination.

11. **What is the order of operations for NAT and ACLs?**
    Inside to outside: inbound ACL, routing, NAT, outbound ACL. Outside to inside: inbound ACL, NAT, routing, outbound ACL.

12. **Which address do you use in an ACL on the outside interface inbound?**
    The public (inside global) address, because NAT hasn't happened yet.

13. **Disadvantages of NAT?**
    Breaks end-to-end connectivity, adds delay, complicates troubleshooting and logging, and breaks some protocols (needs ALG).

14. **What is hairpin NAT?**
    Allowing inside users to reach an inside server through its public address.

15. **What is NAT-T?**
    NAT traversal for IPsec: encapsulating ESP in UDP 4500 so VPNs work through NAT.

16. **What is a NAT exemption (no-NAT)?**
    A rule excluding VPN or internal traffic from translation.

17. **What is CGNAT?**
    An ISP performing NAT between customers (100.64.0.0/10) and its public addresses.

18. **Do you need NAT with IPv6?**
    No, there are enough global addresses. NAT66/NPTv6 exist but are rare; NAT64 helps IPv6 clients reach IPv4 servers.

19. **Dynamic NAT: users report some can't get internet. What is likely?**
    The pool is exhausted. Use PAT or enlarge the pool, check `show ip nat statistics`.

20. **NAT is configured but nothing is translated. What do you check?**
    Inside/outside interface roles, ACL matching the source, traffic entering the inside interface, routing, and `show ip nat statistics`.

### ACL

21. **What is an ACL?**
    An ordered list of permit/deny rules used to filter traffic and select traffic for other features.

22. **What is the implicit deny?**
    An invisible `deny any` at the end of every ACL. Anything not permitted is dropped.

23. **How does the router process an ACL?**
    Top to bottom; the first match is applied and processing stops.

24. **Standard vs extended ACL?**
    Standard matches the source IP only (1-99). Extended matches source, destination, protocol and ports (100-199).

25. **Where do you place standard and extended ACLs?**
    Standard near the destination; extended near the source.

26. **What are named ACLs and why use them?**
    ACLs with a name instead of a number; easier to read and edit with sequence numbers.

27. **What is a wildcard mask?**
    An inverse mask: 0 = must match, 1 = ignore. Wildcard = 255.255.255.255 minus the subnet mask.

28. **Wildcard for 192.168.1.0/26? For a single host? For any?**
    0.0.0.63; 0.0.0.0 (or `host`); 255.255.255.255 (or `any`).

29. **Write an ACL to allow only HTTPS from 192.168.1.0/24 to the server 10.0.0.10.**
    `permit tcp 192.168.1.0 0.0.0.255 host 10.0.0.10 eq 443` (and the implicit deny blocks the rest).

30. **How many ACLs can an interface have?**
    One per direction (in and out) per protocol (IPv4/IPv6).

31. **Inbound vs outbound ACL?**
    Inbound filters packets entering the interface (before routing); outbound filters packets leaving (after routing).

32. **Does an ACL filter traffic generated by the router?**
    An interface ACL doesn't filter traffic originated by the router itself.

33. **How do you restrict SSH access to a router?**
    A standard ACL applied with `access-class <ACL> in` under the VTY lines and `transport input ssh`.

34. **How do you edit an ACL without removing it?**
    Use named ACLs (or the `ip access-list` mode) and add/remove entries by sequence number.

35. **What does `established` do?**
    Matches TCP packets with ACK or RST set (return traffic), in stateless ACLs.

36. **What is a reflexive ACL? A time-based ACL?**
    Reflexive creates temporary return rules for outbound sessions (pseudo-stateful). Time-based applies a rule only during a time-range.

37. **How do you verify an ACL is working?**
    `show access-lists` (match counters), `show ip interface` (applied ACL), and test traffic with ping/telnet.

38. **Router vs firewall ACL?**
    Router ACLs are stateless and Layers 3/4; firewalls are stateful with application awareness.

### Scenarios

39. **After applying an ACL, all traffic is blocked. Why?**
    The implicit deny: no permit rule matched. Add the required permits (or `permit ip any any` at the end when appropriate).

40. **You applied an ACL but a blocked host can still reach the server. Why?**
    A broader permit earlier in the list, wrong wildcard mask, wrong interface or direction, or the traffic takes another path.

41. **A user needs access to an internal web server from the internet. Outline the steps.**
    Static NAT/port forward (public IP:443 to private IP:443), allow the traffic in the outside ACL/firewall to the public IP, make sure routing and DNS point to the public IP, check logs/hit counters.

42. **How can you safely test an ACL on a remote router?**
    Use `reload in 10` as a safety net (cancel with `reload cancel`), keep a second session/console, apply in a maintenance window.

43. **You must block Facebook-like access for guests but allow everything else. Can a standard router ACL do it?**
    Not reliably: ACLs match IPs/ports, and sites use many IPs. Use a next-gen firewall/URL filtering or a DNS filter.

44. **Why do users behind PAT sometimes see the "wrong IP" on websites?**
    All users share one public IP, so websites see the PAT address, and some sites limit connections per IP.

---

## My notes

Chetan Amminabhavi
