# IP Addressing, Subnetting, VLSM, Summarization and IPv6

## Concepts checklist

- [ ] IPv4 address structure (network part and host part)
- [ ] Classes A to E, private, loopback, APIPA
- [ ] Subnet mask and CIDR notation
- [ ] Subnetting: the easy "block size" method
- [ ] How many hosts and subnets (formulas)
- [ ] VLSM (different sized subnets)
- [ ] Summarization (supernetting)
- [ ] IPv6: format, address types, SLAAC, EUI-64
- [ ] Troubleshooting IP addressing problems
- [ ] Labs 1 to 4 completed

---

## In simple words (read this first)

An **IP address** is like a **home address** (a postal address) for a device.

| Postal address | IP address |
|---|---|
| **PIN code / area** of the city | **Network part**: which network the device is in |
| **House number** | **Host part**: which device inside that network |

The **subnet mask** says **where the area ends and the house number starts**.

**Subnetting** means taking one big network and **cutting it into smaller networks**, like dividing one big apartment complex into separate buildings so each department has its own building. Reasons: less wasted addresses, smaller broadcast domains, better security, and easier management.

**One-line summary:** IP address = who + where. Mask = where the network ends. Subnetting = cutting a big network into smaller ones.

---

## 1. IPv4 basics

- **32 bits**, written as 4 **octets** (8 bits each) in decimal: `192.168.1.10`
- Each octet is 0 to 255
- Total addresses: 2^32 ≈ 4.3 billion (this is why IPv4 ran out and NAT/IPv6 exist)

### Binary conversion trick
Each bit has a value: **128 64 32 16 8 4 2 1**. Add the values of the bits set to 1.
- 192 = 128 + 64 = `11000000`
- 168 = 128 + 32 + 8 = `10101000`
- 10 = 8 + 2 = `00001010`
- 255 = `11111111`

### Special addresses in every network
| Address | Meaning |
|---|---|
| **Network address** | All host bits = 0 (identifies the network, e.g. 192.168.1.0) |
| **Broadcast address** | All host bits = 1 (everyone in the network, e.g. 192.168.1.255) |
| **Usable hosts** | Everything between them |

---

## 2. Classful addressing (history, still asked in interviews)

| Class | First octet | Default mask | Use | Hosts per network |
|---|---|---|---|---|
| **A** | **1 to 126** | /8 (255.0.0.0) | Very large networks | 16,777,214 |
| **B** | **128 to 191** | /16 (255.255.0.0) | Medium | 65,534 |
| **C** | **192 to 223** | /24 (255.255.255.0) | Small | 254 |
| **D** | 224 to 239 | - | **Multicast** | - |
| **E** | 240 to 255 | - | Experimental/reserved | - |

127.0.0.0/8 is **loopback** (127.0.0.1 = "this device itself"), which is why class A shows 1 to 126.

Today we use **classless addressing (CIDR)**: the mask can be any length (/22, /27), regardless of class.

### Private (RFC 1918) addresses: not routable on the internet
| Range | CIDR | Class |
|---|---|---|
| 10.0.0.0 to 10.255.255.255 | **10.0.0.0/8** | A |
| 172.16.0.0 to 172.31.255.255 | **172.16.0.0/12** | B |
| 192.168.0.0 to 192.168.255.255 | **192.168.0.0/16** | C |

Private addresses reach the internet through **NAT**.

### Other special ranges
| Range | Meaning |
|---|---|
| **127.0.0.0/8** | Loopback |
| **169.254.0.0/16** | **APIPA / link-local**: a PC that couldn't get DHCP gives itself this address (a sign of a DHCP problem) |
| **0.0.0.0** | "This host" / default route (0.0.0.0/0) |
| **255.255.255.255** | Limited broadcast |
| **100.64.0.0/10** | Carrier-grade NAT (CGNAT, used by ISPs) |
| **224.0.0.0/4** | Multicast (224.0.0.5 = OSPF, 224.0.0.10 = EIGRP) |
| **192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24** | Documentation (examples) |

---

## 3. Subnet masks and CIDR

A mask is a string of 1s followed by 0s. **1 = network bits, 0 = host bits.**

`/24` = 24 ones = `11111111.11111111.11111111.00000000` = `255.255.255.0`

### Mask table (must memorize the last octet values)
| Bits in last octet | Value | Example CIDR |
|---|---|---|
| 1 | 128 | /25 |
| 2 | 192 | /26 |
| 3 | 224 | /27 |
| 4 | 240 | /28 |
| 5 | 248 | /29 |
| 6 | 252 | /30 |
| 7 | 254 | /31 |
| 8 | 255 | /32 |

### Quick CIDR reference
| CIDR | Mask | Block size | Total IPs | Usable hosts |
|---|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 256 | **254** |
| /25 | 255.255.255.128 | 128 | 128 | **126** |
| /26 | 255.255.255.192 | 64 | 64 | **62** |
| /27 | 255.255.255.224 | 32 | 32 | **30** |
| /28 | 255.255.255.240 | 16 | 16 | **14** |
| /29 | 255.255.255.248 | 8 | 8 | **6** |
| /30 | 255.255.255.252 | 4 | 4 | **2** |
| /31 | 255.255.255.254 | 2 | 2 | 2 (point-to-point only, RFC 3021) |
| /32 | 255.255.255.255 | 1 | 1 | 1 (a single host / loopback) |

Bigger: /23 = 510 hosts, /22 = 1022, /21 = 2046, /20 = 4094, /16 = 65,534.

### Formulas
- **Usable hosts per subnet = 2^h − 2** (h = number of host bits)
- **Number of subnets = 2^s** (s = number of bits borrowed from the host part)
- **Block size (increment) = 256 − mask value in the interesting octet**

---

## 4. Subnetting: the easy method (step by step)

**Method: find the "interesting octet" (the one where the mask is not 255 or 0), then use the block size.**

### Example 1: What are the network, broadcast and hosts for 192.168.10.77/27?
1. /27 → mask 255.255.255.**224** (interesting octet = 4th)
2. Block size = 256 − 224 = **32**
3. Subnets start at multiples of 32: 0, 32, **64**, 96, ...
4. 77 falls between 64 and 96 → **Network = 192.168.10.64**
5. Next network is 96, so **Broadcast = 192.168.10.95** (96 − 1)
6. **Usable hosts = 192.168.10.65 to 192.168.10.94** (30 hosts)

### Example 2: 172.16.50.10/20
1. /20 → mask 255.255.**240**.0 (interesting octet = 3rd)
2. Block size = 256 − 240 = **16**
3. Multiples of 16 in the 3rd octet: ... 32, **48**, 64. 50 is in [48, 64)
4. **Network = 172.16.48.0**
5. **Broadcast = 172.16.63.255** (next network 172.16.64.0, minus 1)
6. **Usable = 172.16.48.1 to 172.16.63.254** (4094 hosts)

### Example 3: Divide 192.168.1.0/24 into 4 equal subnets
1. 4 subnets = 2^2 → borrow **2 bits** → /26
2. Block size = 64
3. Subnets:

| Subnet | Network | Usable range | Broadcast |
|---|---|---|---|
| 1 | 192.168.1.0/26 | .1 to .62 | .63 |
| 2 | 192.168.1.64/26 | .65 to .126 | .127 |
| 3 | 192.168.1.128/26 | .129 to .190 | .191 |
| 4 | 192.168.1.192/26 | .193 to .254 | .255 |

### Example 4: "I need 50 hosts per subnet. Which mask?"
1. 2^h − 2 ≥ 50 → h = 6 (62 hosts)
2. Host bits = 6 → mask = 32 − 6 = **/26**

### Are two IPs in the same subnet?
Find the network address of both with the mask. Same network address = same subnet. (192.168.1.70/26 and 192.168.1.100/26 → both in 192.168.1.64/26 → same subnet.)

### Cheat sheet: "which subnet am I in?" for the last octet
`network = IP − (IP mod block size)`. Example: 77 − (77 mod 32 = 13) = 64.

---

## 5. VLSM (Variable Length Subnet Masking)

Normal subnetting makes **all subnets the same size**, which wastes addresses. **VLSM** uses **different masks** for different needs: a /30 for a point-to-point link, a /25 for a big LAN.

### VLSM rules
1. **Sort requirements from largest to smallest**
2. Assign the **largest first**, starting at the beginning of the address block
3. The next subnet starts right after the previous one ends
4. Check no overlap

### Worked example: 192.168.1.0/24
Requirements: LAN A = 100 hosts, LAN B = 50, LAN C = 25, LAN D = 10, one WAN link = 2.

| Network | Hosts needed | Mask | Subnet | Range (usable) | Broadcast |
|---|---|---|---|---|---|
| LAN A | 100 (needs 126) | **/25** | 192.168.1.0/25 | .1 to .126 | .127 |
| LAN B | 50 (needs 62) | **/26** | 192.168.1.128/26 | .129 to .190 | .191 |
| LAN C | 25 (needs 30) | **/27** | 192.168.1.192/27 | .193 to .222 | .223 |
| LAN D | 10 (needs 14) | **/28** | 192.168.1.224/28 | .225 to .238 | .239 |
| WAN | 2 | **/30** | 192.168.1.240/30 | .241 to .242 | .243 |

Free space left: 192.168.1.244 to .255 for future links.

---

## 6. Route summarization (supernetting)

**Summarization** replaces many routes with **one shorter-mask route**. Benefits: smaller routing tables, faster convergence, hides flapping, less CPU/memory.

### How to summarize (step by step)
Example: 192.168.0.0/24, 192.168.1.0/24, 192.168.2.0/24, 192.168.3.0/24
1. Look at the interesting octet (3rd): 0, 1, 2, 3
2. Write in binary: `00000000`, `00000001`, `00000010`, `00000011`
3. **Common (matching) bits from the left** = first 6 bits
4. Network bits = 16 + 6 = **/22**
5. Summary = **192.168.0.0/22**

Rule of thumb: the number of networks must be a **power of 2** and the **first one must be aligned** (a multiple of that count). Four networks starting at .0, .4, .8 etc. → /22. 

More examples:
| Networks | Summary |
|---|---|
| 10.1.4.0/24 to 10.1.7.0/24 | **10.1.4.0/22** |
| 172.16.16.0/24 to 172.16.31.0/24 | **172.16.16.0/20** |
| 192.168.10.0/26, .64/26, .128/26, .192/26 | **192.168.10.0/24** |
| 10.0.0.0/24 and 10.0.1.0/24 | **10.0.0.0/23** |

**Warning:** a summary must include **only** the networks you own. A summary that covers extra addresses can **black-hole traffic** (traffic to non-existent addresses attracted to you). Use **longest prefix match**: a more specific route always wins over a summary.

### Summary commands
```
! Static summary
ip route 10.1.4.0 255.255.252.0 10.0.0.2

! EIGRP (on the interface)
interface g0/1
 ip summary-address eigrp 100 10.1.4.0 255.255.252.0

! OSPF (on an ABR or ASBR)
router ospf 1
 area 1 range 10.1.4.0 255.255.252.0       ! ABR, inter-area
 summary-address 10.1.4.0 255.255.252.0    ! ASBR, external

! BGP
router bgp 65001
 aggregate-address 10.1.4.0 255.255.252.0 summary-only
```

---

## 7. IPv6

IPv4 ran out of addresses. **IPv6 has 128 bits** → 3.4 × 10^38 addresses (every device can have a public address, so NAT isn't required).

### Format
- 8 groups of 4 hex digits separated by colons: `2001:0db8:0000:0000:0000:ff00:0042:8329`
- **Compression rules:**
  1. Drop leading zeros in each group: `2001:db8:0:0:0:ff00:42:8329`
  2. Replace **one** run of all-zero groups with `::` (only once): `2001:db8::ff00:42:8329`
- Prefix length: `/64` is the standard for LANs (64-bit network, 64-bit interface ID)

### IPv6 address types
| Type | Prefix | Meaning |
|---|---|---|
| **Global unicast (GUA)** | `2000::/3` (starts with 2 or 3) | Public, routable (like public IPv4) |
| **Link-local** | **`FE80::/10`** | Works only on the local link, auto-generated on every interface, **used by routing protocols and neighbor discovery** |
| **Unique local (ULA)** | `FC00::/7` (usually `FD..`) | Private, like RFC 1918 |
| **Multicast** | **`FF00::/8`** | One to many. `FF02::1` all nodes, `FF02::2` all routers, `FF02::5` OSPFv3 |
| **Loopback** | `::1/128` | Itself |
| **Unspecified** | `::/128` | "No address yet" |
| **Default route** | `::/0` | |
| **Anycast** | From the unicast space | Nearest of a group |

**IPv6 has no broadcast.** It uses multicast.

### How a host gets an IPv6 address
| Method | Explanation |
|---|---|
| **Static** | Manual |
| **SLAAC** (Stateless Address Autoconfiguration) | The router sends **Router Advertisements (RA)** with the prefix. The host builds its own address (prefix + interface ID). **No DHCP needed** |
| **Stateless DHCPv6** | SLAAC for the address, DHCPv6 for extra info (DNS) |
| **Stateful DHCPv6** | DHCPv6 gives the address too |

### EUI-64 (building the interface ID from a MAC)
MAC `00:11:22:33:44:55`:
1. Split in half: `001122` | `334455`
2. Insert **FFFE** in the middle: `001122 FFFE 334455`
3. **Flip the 7th bit** (U/L bit) of the first byte: `00` (00000000) → `02` (00000010)
4. Interface ID = `0211:22FF:FE33:4455`
5. With prefix `2001:db8:1:1::/64` → **2001:db8:1:1:211:22ff:fe33:4455**

### Neighbor Discovery (NDP) replaces ARP
Uses ICMPv6: **NS/NA** (Neighbor Solicitation/Advertisement, like ARP), **RS/RA** (Router Solicitation/Advertisement), **DAD** (Duplicate Address Detection), redirect.

### IPv6 basic configuration
```
ipv6 unicast-routing                      ! turn the router into an IPv6 router
interface g0/0
 ipv6 address 2001:db8:1:1::1/64
 ipv6 address fe80::1 link-local
 no shutdown
interface g0/1
 ipv6 address 2001:db8:2:2::/64 eui-64
ipv6 route ::/0 2001:db8:12::1
```

### IPv4 to IPv6 transition
| Method | Meaning |
|---|---|
| **Dual stack** | Both IPv4 and IPv6 on the same device (most common) |
| **Tunneling** | IPv6 packets carried inside IPv4 (6to4, GRE, ISATAP) |
| **NAT64 / DNS64** | Translation between IPv6 and IPv4 |

### IPv4 vs IPv6
| | IPv4 | IPv6 |
|---|---|---|
| Size | 32 bits | 128 bits |
| Notation | Decimal with dots | Hex with colons |
| Broadcast | Yes | **No** (multicast) |
| Configuration | DHCP/manual | **SLAAC**, DHCPv6, manual |
| Header | Variable (20 to 60 bytes), has checksum | Fixed **40 bytes**, no checksum |
| Fragmentation | Routers and hosts | **Source host only** |
| IPsec | Optional | Built in (supported) |
| Address resolution | ARP | **NDP (ICMPv6)** |
| NAT | Needed | Not required |

---

## Key commands

```
! Windows / Linux
ipconfig /all            or    ip addr show
ipconfig /renew
ping 192.168.1.1
ping -6 2001:db8::1
tracert / traceroute
arp -a        (IPv6: ip -6 neigh / netsh interface ipv6 show neighbors)

! Cisco
show ip interface brief
show ip interface g0/0
show running-config interface g0/0
show ip route
show ip route connected
show ipv6 interface brief
show ipv6 interface g0/0
show ipv6 route
show ipv6 neighbors
ping ipv6 2001:db8:12::2
```

### Troubleshooting IP addressing
| Symptom | Likely cause | Check |
|---|---|---|
| Can't reach anyone, `169.254.x.x` address | DHCP failed (APIPA) | DHCP server, VLAN, `ip helper-address` |
| Can reach local hosts, not other networks | Wrong/missing **default gateway** | `ipconfig`, gateway reachable? |
| Can reach some local hosts, not others | **Wrong subnet mask** (hosts think they are in different subnets) | Compare masks |
| Intermittent connectivity | **Duplicate IP address** | `arp -a`, MAC changing, duplicate IP warnings |
| Can ping IP but not name | DNS issue | `nslookup` |
| New subnet unreachable from far away | Missing route/summary mismatch | `show ip route` |
| Router interface up/up but no ping | Mask mismatch between neighbors, ACL | `show ip interface` |

1. Check **IP, mask, gateway, DNS** on the host
2. Is the gateway in the **same subnet** as the host?
3. Is the IP the **network or broadcast address** of that subnet (invalid)?
4. **Overlapping subnets** on two router interfaces (the router refuses: `% x.x.x.x overlaps with ...`)
5. **Mask mismatch** on a point-to-point link (a /30 on one side, /24 on the other)

---

## Labs

All labs work in **Packet Tracer**, **CML** or **EVE-NG**.

### Lab 1: Subnet a /24 into three LANs

**Topology**

<img width="992" height="844" alt="lab1-topology" src="https://github.com/user-attachments/assets/ac4be7f9-ba38-49ef-92db-27bbc730a41a" />


**Task:** Divide `192.168.10.0/24` into subnets of 62 hosts each (a /26) and use three of them.

| LAN | Subnet | Router interface | Host range | Broadcast |
|---|---|---|---|---|
| Sales | 192.168.10.0/26 | Gi0/0 192.168.10.1 | .1 to .62 | .63 |
| HR | 192.168.10.64/26 | Gi0/1 192.168.10.65 | .65 to .126 | .127 |
| IT | 192.168.10.128/26 | Gi0/2 192.168.10.129 | .129 to .190 | .191 |

**Config (R1)**
```
interface g0/0
 ip address 192.168.10.1 255.255.255.192
 no shutdown
interface g0/1
 ip address 192.168.10.65 255.255.255.192
 no shutdown
interface g0/2
 ip address 192.168.10.129 255.255.255.192
 no shutdown
```
**Verify:** `show ip route connected` and ping between PCs on different LANs (PC gateways = router interface IPs).

**Experiments**
- Give a PC a wrong mask (/24) and see which hosts it can/can't reach
- Try to configure an overlapping subnet on another interface (the router rejects it)
- Set a PC's IP to the **broadcast address** of its subnet and note the error
- Use `ping 192.168.10.63` (a broadcast) and notice the behavior

### Lab 2: VLSM design with two routers

**Topology**

<img width="1568" height="404" alt="lab2-topology" src="https://github.com/user-attachments/assets/3df4cc2e-80d4-4ca0-90ab-867e320d0e4c" />


**Task:** Use the table from section 5 (192.168.1.0/24 split into /25, /26, /27, /28 and a /30).

**Config (summary)**
```
! R1
interface g0/0   ! LAN A
 ip address 192.168.1.1 255.255.255.128
interface g0/1   ! LAN B
 ip address 192.168.1.129 255.255.255.192
interface g0/2   ! WAN
 ip address 192.168.1.241 255.255.255.252
ip route 192.168.1.192 255.255.255.224 192.168.1.242
ip route 192.168.1.224 255.255.255.240 192.168.1.242
! R2
interface g0/0   ! WAN
 ip address 192.168.1.242 255.255.255.252
interface g0/1   ! LAN C
 ip address 192.168.1.193 255.255.255.224
interface g0/2   ! LAN D
 ip address 192.168.1.225 255.255.255.240
ip route 192.168.1.0 255.255.255.128 192.168.1.241
ip route 192.168.1.128 255.255.255.192 192.168.1.241
```
**Verify:** all LANs can ping each other; `show ip route` shows connected and static routes with different masks (`is variably subnetted`).

**Experiment:** Re-design the same requirement with **fixed /26 subnets** and see that you run out of space (shows why VLSM matters).

### Lab 3: Route summarization

**Topology**

<img width="1454" height="764" alt="lab3-topology" src="https://github.com/user-attachments/assets/30724aed-33ee-4471-a402-e7ca35ac905a" />


**Steps**
1. On R2 create 4 loopbacks (or LANs): 10.1.4.1/24, 10.1.5.1/24, 10.1.6.1/24, 10.1.7.1/24. Link R1-R2: 10.0.0.0/30
2. On R1 add **four static routes** (one per /24) via 10.0.0.2. Count the routes in `show ip route`
3. Remove them and add **one summary**: `ip route 10.1.4.0 255.255.252.0 10.0.0.2`
4. Ping all four networks from R1 (works with one route)
5. Add a more specific route 10.1.5.0/24 via a different next hop and verify **longest prefix match** (`show ip route 10.1.5.1`)
6. Try the summary with a protocol: `ip summary-address eigrp ...` or OSPF `area range`

**Learn:** the summarization binary method (4 networks → /22), and that the longest prefix wins.

### Lab 4: IPv6 addressing (static, EUI-64 and SLAAC)

**Topology**

<img width="1568" height="194" alt="lab4-topology" src="https://github.com/user-attachments/assets/cb5a3d78-90cb-4d24-991f-7aee965caf14" />


**Config**
```
! R1
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:db8:1:1::1/64
 no shutdown
interface g0/1
 ipv6 address 2001:db8:12::1/64
 no shutdown
ipv6 route 2001:db8:2:2::/64 2001:db8:12::2

! R2
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:db8:12::2/64
 no shutdown
interface g0/1
 ipv6 address 2001:db8:2:2::/64 eui-64
 no shutdown
ipv6 route 2001:db8:1:1::/64 2001:db8:12::1
```
**Steps**
1. Set PC1 and PC2 to IPv6 **automatic (SLAAC)**; they build addresses from the router's prefix
2. `show ipv6 interface brief`: see the link-local (FE80::) and global addresses. Compare R2's g0/1 with the **EUI-64** calculation from the MAC
3. `show ipv6 neighbors` (NDP table, like ARP)
4. `ping 2001:db8:2:2::<PC2>` from PC1
5. Use `ipv6 nd` options or `debug ipv6 nd` (carefully) to see Router Advertisements

**Learn:** IPv6 format, link-local vs global, SLAAC and EUI-64.

**Bonus labs**
- Subnet a /48 into /64 LANs
- Dual stack: run IPv4 and IPv6 on the same links
- Practice 20 random subnetting questions (network, broadcast, range) without a calculator
- Configure OSPFv3 or an IPv6 default route

---

## Interview questions

### IPv4 and classes

1. **What is an IP address?**
   A logical Layer 3 address that identifies a device and its network. IPv4 is 32 bits.

2. **What are the IP address classes and ranges?**
   A 1-126, B 128-191, C 192-223, D 224-239 (multicast), E 240-255 (reserved).

3. **What are the private IP ranges?**
   10.0.0.0/8, 172.16.0.0/12 (172.16 to 172.31), 192.168.0.0/16.

4. **What is APIPA?**
   169.254.0.0/16 self-assigned address when no DHCP server answers. It indicates a DHCP problem.

5. **What is the loopback address?**
   127.0.0.1 (the 127.0.0.0/8 range), used to test the local TCP/IP stack.

6. **What are the network and broadcast addresses?**
   Network address = all host bits 0; broadcast = all host bits 1. Neither can be assigned to a host.

7. **What is CGNAT/100.64.0.0/10?**
   Address space used by ISPs for carrier-grade NAT between customers and the ISP network.

8. **What is the difference between public and private IPs?**
   Public IPs are unique and routable on the internet; private ones are reused internally and need NAT to reach the internet.

### Subnetting

9. **What is a subnet mask?**
   A 32-bit value marking which bits are network and which are host.

10. **What is CIDR?**
    Classless Inter-Domain Routing: using prefix lengths (/22) instead of classes, allowing flexible subnets and summarization.

11. **How many usable hosts in a /26? /27? /28? /29? /30?**
    62, 30, 14, 6, 2.

12. **What is the formula for hosts per subnet?**
    2^h − 2, where h is the number of host bits.

13. **Network, broadcast and range for 192.168.1.130/26?**
    Block 64: 128 to 191. Network 192.168.1.128, broadcast 192.168.1.191, hosts .129 to .190.

14. **Network address for 10.5.77.200/21?**
    Mask 255.255.248.0, block 8 in the 3rd octet: 77 → 72. Network 10.5.72.0, broadcast 10.5.79.255.

15. **Which mask do you need for 500 hosts?**
    2^9 − 2 = 510, so 9 host bits → /23 (255.255.254.0).

16. **How do you divide a /24 into 8 equal subnets?**
    Borrow 3 bits → /27, block size 32 (30 hosts each).

17. **Why does a /31 exist?**
    For point-to-point links (RFC 3021), saving an address pair. A /31 has two addresses with no network or broadcast.

18. **What is a /32?**
    A host route, used for loopbacks and single-host entries.

19. **Are 192.168.1.70/26 and 192.168.1.100/26 in the same subnet?**
    Yes. Block size is 64, so both fall in 192.168.1.64/26 (range .64 to .127). In contrast, 192.168.1.70/26 and 192.168.1.130/26 are in different subnets (.64 and .128).

20. **Why is 192.168.1.255/24 not a valid host address?**
    It is the broadcast address of 192.168.1.0/24.

### VLSM and summarization

21. **What is VLSM and why use it?**
    Using different mask lengths within the same address block so each subnet fits its need, saving addresses.

22. **What is the rule for VLSM allocation?**
    Allocate the largest subnet first, then the next sizes in decreasing order, with no overlaps.

23. **What is route summarization?**
    Combining many contiguous routes into one with a shorter mask.

24. **Summarize 192.168.4.0/24 to 192.168.7.0/24.**
    192.168.4.0/22.

25. **Summarize 10.1.0.0/24 and 10.1.1.0/24 and 10.1.2.0/24.**
    Three networks don't fit one clean summary. Use 10.1.0.0/23 + 10.1.2.0/24, or 10.1.0.0/22 (which also covers 10.1.3.0/24, so only if that's acceptable).

26. **What is the risk of summarization?**
    A summary can include addresses you don't own, creating black holes or attracting traffic you can't deliver. Always check coverage.

27. **What is the longest prefix match?**
    The router chooses the route with the most specific (longest) matching mask, regardless of the routing protocol or metric.

28. **Benefits of summarization?**
    Smaller routing tables, less CPU/memory, faster convergence, and flaps hidden from the rest of the network.

### IPv6

29. **Why IPv6?**
    IPv4 address exhaustion; IPv6 has 128-bit addresses, simpler headers, built-in autoconfiguration.

30. **How do you shorten an IPv6 address?**
    Remove leading zeros in each group and replace one run of consecutive all-zero groups with `::` (only once).

31. **What are the IPv6 address types?**
    Global unicast (2000::/3), link-local (FE80::/10), unique local (FC00::/7), multicast (FF00::/8), loopback (::1), anycast.

32. **Does IPv6 have broadcast?**
    No. It uses multicast (FF02::1 for all nodes) and NDP.

33. **What is a link-local address?**
    An automatically generated FE80::/10 address, valid only on the local link; used for neighbor discovery and next hops of routing protocols.

34. **What is SLAAC?**
    Stateless Address Autoconfiguration: hosts build their address from the prefix in a Router Advertisement plus an interface ID (EUI-64 or random).

35. **What is EUI-64?**
    A method creating a 64-bit interface ID from the MAC by inserting FFFE in the middle and flipping the 7th bit.

36. **What replaces ARP in IPv6?**
    NDP (Neighbor Discovery Protocol) using ICMPv6 (NS/NA).

37. **What is dual stack?**
    Running IPv4 and IPv6 at the same time on devices and networks.

38. **Which IPv6 prefix length is standard for LANs?**
    /64 (needed for SLAAC).

39. **Which command enables IPv6 routing on a Cisco router?**
    `ipv6 unicast-routing`.

### Scenarios

40. **A PC has 169.254.10.5. What does it mean and what do you check?**
    It couldn't reach a DHCP server. Check the cable/port, VLAN, DHCP server and scope, `ip helper-address`, DHCP snooping trust, and the DHCP relay path.

41. **A PC can ping the local network but not the internet. What do you check?**
    Default gateway setting on the PC, gateway reachability, router default route, NAT, and DNS if only names fail.

42. **Two hosts have the same IP. What happens and how do you find it?**
    Intermittent connectivity for both. Check the ARP table for a changing MAC (`show arp`), `show mac address-table`, and OS duplicate IP warnings.

43. **Design question: you have 10.10.0.0/16 and 4 sites each needing about 500 users plus WAN links. How do you plan?**
    Give each site a /23 (510 hosts, e.g. 10.10.0.0/23, 10.10.2.0/23, ...) so each site can summarize as a single route, use /30 or /31 links for WAN from a separate block, and leave space for growth.

---

## My notes

Chetan Amminabhavi
