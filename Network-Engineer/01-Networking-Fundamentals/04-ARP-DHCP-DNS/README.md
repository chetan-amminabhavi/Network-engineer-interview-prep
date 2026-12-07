# ARP, DHCP and DNS

## Concepts checklist

- [ ] ARP: IP to MAC, request/reply, cache, gratuitous ARP, proxy ARP
- [ ] ARP problems and attacks
- [ ] DHCP: DORA process, lease, options, scopes and reservations
- [ ] DHCP relay (`ip helper-address`) and DHCP configuration on a router
- [ ] DNS: how a name is resolved, record types, recursive vs iterative
- [ ] DNS caching, TTL, and common DNS issues
- [ ] Troubleshooting ARP, DHCP and DNS
- [ ] Labs 1 to 4 completed

---

## In simple words (read this first)

Three small protocols that make a network work **without you noticing**. Imagine you walk into a new office:

| Protocol | Office story | Technical job |
|---|---|---|
| **DHCP** | At reception you get a **visitor badge** with your seat number, the exit door and the phone directory | Automatically gives a device an **IP address, mask, gateway and DNS** |
| **DNS** | You want to call "Rahul from Sales". The **phone directory** gives you his extension number | Converts **names** (google.com) to **IP addresses** |
| **ARP** | You know Rahul's desk number (IP), but you need to know **which person (MAC)** sits there. You shout "Who is at desk 20?" | Finds the **MAC address** for an IP in the same network |

**Order when a new PC joins and opens a website:**
1. **DHCP** gets an IP address
2. **DNS** turns `www.google.com` into an IP
3. **ARP** finds the MAC of the gateway to send the packet out

**One-line summary:** DHCP = gives the address. DNS = name to IP. ARP = IP to MAC.

---

# Part 1: ARP (Address Resolution Protocol)

## 1. What is ARP and why is it needed?

Layer 3 uses **IP addresses**, but Ethernet frames need **MAC addresses**. ARP finds **the MAC address that belongs to a known IP address** on the **same subnet**.

### How ARP works (step by step)
PC1 (192.168.1.10) wants to send to PC2 (192.168.1.20):
1. PC1 checks its **ARP cache**. No entry for .20
2. PC1 sends an **ARP Request**, a **broadcast** (destination MAC `FFFF.FFFF.FFFF`): "Who has 192.168.1.20? Tell 192.168.1.10"
3. All hosts in the VLAN receive it. Only PC2 replies
4. PC2 sends an **ARP Reply**, **unicast** to PC1: "192.168.1.20 is at BBBB.BBBB.BBBB"
5. PC1 stores it in its **ARP cache** (typically for minutes) and sends the frame

### If the destination is in another subnet
The PC ARPs for its **default gateway's MAC**, not for the remote host. The packet has the real destination IP, but the frame goes to the router's MAC.

### Facts
| Fact | Detail |
|---|---|
| Layer | Between Layer 2 and 3 |
| Request | **Broadcast** |
| Reply | **Unicast** |
| EtherType | 0x0806 |
| Scope | Only inside one **broadcast domain** (routers don't forward ARP) |
| Cache timeout | Cisco IOS **4 hours**; Windows ~ 15 to 45 s (reachable time, random); Linux ~ 30 s to a few minutes |
| IPv6 | Replaced by **NDP** |

### Special types
| Type | Meaning |
|---|---|
| **Gratuitous ARP** | A device announces **its own** IP/MAC (sender IP = target IP) without being asked. Used to detect **duplicate IPs**, update other devices' caches after a failover (HSRP/VRRP, NIC teaming, vMotion) |
| **Proxy ARP** | A router **answers ARP requests on behalf of hosts in another network** (using its own MAC). Lets a host without a default gateway reach other subnets. Often **disabled** for security (`no ip proxy-arp`) |
| **Reverse ARP / InARP** | Old uses (RARP: MAC to IP; Inverse ARP: Frame Relay) |
| **ARP probe** | Check if an IP is in use before taking it |

### ARP problems and attacks
| Problem | Explanation | Fix |
|---|---|---|
| **Duplicate IP** | Two devices with one IP; the ARP cache flips between two MACs | Find the owners with `show arp`, MAC table |
| **ARP spoofing / poisoning** | Attacker sends fake ARP replies to become a man-in-the-middle | **DAI** (Dynamic ARP Inspection), static ARP for critical devices |
| **ARP flooding / storms** | Many ARPs from a scan or loop | Storm control, find the source |
| **Incomplete ARP entry** | `show ip arp` shows "Incomplete": no one replied | Host down, wrong IP, VLAN issue |

### Commands
```
! Windows / Linux
arp -a                    ip neigh
arp -d *                  (clear the cache)

! Cisco
show ip arp
show arp
clear ip arp 192.168.1.20
arp 192.168.1.50 aaaa.bbbb.cccc arpa       ! static ARP entry
show ip interface g0/0 | include proxy
no ip proxy-arp
debug arp                                 ! carefully
```

---

# Part 2: DHCP (Dynamic Host Configuration Protocol)

## 2. What is DHCP?

DHCP automatically gives devices their network settings so nobody has to type them manually:
- **IP address and subnet mask**
- **Default gateway**
- **DNS servers**
- Optional: domain name, NTP, TFTP server (option 150 for IP phones), WLC address (option 43)

| Facts | |
|---|---|
| Transport | **UDP**, server **port 67**, client **port 68** |
| Messages | Broadcast at first (the client has no IP) |
| Benefits | Less manual work, no typing mistakes, no duplicate IPs, central control |

## 3. The DORA process

```
Client (no IP)                                    DHCP server
   | -- 1. DISCOVER (broadcast, src 0.0.0.0) --->      |  "Is there a DHCP server?"
   | <- 2. OFFER (IP 192.168.1.50, mask, GW, DNS) --   |  "You can have this"
   | -- 3. REQUEST (broadcast, accepts the offer) --->  |  "I'll take it"
   | <- 4. ACK (lease time, options) ----------------  |  "Confirmed"
```

![DORA diagram](images/lab2-topology.png)

**Remember D.O.R.A.: Discover, Offer, Request, Acknowledge.**

- **Discover** is a **broadcast** (source 0.0.0.0, destination 255.255.255.255)
- **Request** is also a broadcast, so **other DHCP servers know** which offer was chosen
- A **NAK** is sent if the request is invalid (for example the client moved to another network)
- **Decline:** the client found the IP already in use (ARP probe) and rejects the offer
- **Release:** the client gives the address back

### Lease and renewal
| Timer | When | What happens |
|---|---|---|
| **T1** | **50%** of the lease | Client **renews** with the same server (unicast) |
| **T2** | **87.5%** of the lease | Client tries to renew with **any** server (broadcast) |
| Lease end | 100% | The address is dropped; the client restarts DORA |

Typical leases: 8 hours (office), 1 day, 7 days; very short (1 hour) for guest Wi-Fi.

### APIPA
If no server answers, Windows assigns **169.254.x.x** (not routable). This is the classic sign of DHCP failure.

## 4. DHCP on a Cisco router/L3 switch (server)

```
! 1. Exclude addresses that must not be given (gateway, servers, printers)
ip dhcp excluded-address 192.168.10.1 192.168.10.20

! 2. Create the pool
ip dhcp pool VLAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8 1.1.1.1
 domain-name chetan.local
 lease 1 0 0                            ! 1 day (days hours minutes)

! 3. Reservation (always give this device the same IP)
ip dhcp pool PRINTER1
 host 192.168.10.30 255.255.255.0
 client-identifier 01aa.bbcc.ddee.ff    ! or hardware-address
 default-router 192.168.10.1
```
Verify:
```
show ip dhcp binding           ! IP, MAC, lease expiry
show ip dhcp pool
show ip dhcp conflict          ! addresses found in use
show ip dhcp server statistics
clear ip dhcp binding *
debug ip dhcp server packet     ! carefully
```

### DHCP client on a router interface
```
interface g0/1
 ip address dhcp
```

## 5. DHCP relay (`ip helper-address`)

**Problem:** DHCP Discover is a **broadcast**, and routers **don't forward broadcasts**. If the DHCP server is in another subnet (usual in companies), clients can't reach it.

**Solution:** configure the router interface facing the clients as a **DHCP relay agent**:
```
interface g0/0                   ! the interface facing the clients
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 10.0.0.2      ! the DHCP server's IP
```
The router converts the broadcast to a **unicast** to the server and puts its own interface IP in the **giaddr** (gateway IP address) field. The server uses the **giaddr to select the right pool** for that subnet.

### Notes
- `ip helper-address` forwards **8 UDP services** by default (including DHCP/BOOTP 67, TFTP, DNS, NTP, NetBIOS, TACACS). Disable extras with `no ip forward-protocol udp <port>`
- Use it on the **client-facing** interface (SVI or sub-interface), not on the server side
- With **DHCP snooping**, the uplink toward the DHCP server must be **trusted**
- Multiple helper addresses can be added for redundancy

### Dual DHCP servers / DHCP failover
Two servers can share a scope (split scope 50/50, or failover/DHCP failover on Windows) for redundancy.

## 6. DHCP troubleshooting

| Symptom | Possible causes | Check |
|---|---|---|
| Client gets 169.254.x.x | No DHCP reachable | Cable/VLAN/port, server running, relay configured |
| Works on one VLAN, not another | Missing **helper-address** or pool for that subnet | Config on the SVI, `giaddr`, `show ip dhcp pool` |
| Wrong gateway/DNS given | Wrong pool options, or **rogue DHCP server** | `ipconfig /all` (which server?), DHCP snooping |
| Pool exhausted | Short of addresses, long leases, many guests | `show ip dhcp pool` (leased addresses), shorten the lease, enlarge scope |
| Duplicate IP | Static device in the pool range | Exclude static addresses, `show ip dhcp conflict` |
| Clients fail after enabling DHCP snooping | Trusted port missing, Option 82 problem | `ip dhcp snooping trust` on uplink |
| Phones don't get config | Missing option 150 / 66 | Add the option to the pool |

---

# Part 3: DNS (Domain Name System)

## 7. What is DNS?

People remember names (`www.google.com`); computers need IPs. **DNS is the internet's phone directory.** It is a **distributed, hierarchical database**.

| Facts | |
|---|---|
| Transport | **UDP 53** (normal queries); **TCP 53** (zone transfers, large replies); DNS over TLS 853; DNS over HTTPS 443 |
| Database | Distributed across millions of servers |
| Caching | Answers are cached for their **TTL** |

### The hierarchy
```
                      . (root)                  13 root server clusters (a to m)
               ┌───────┼────────┐
             .com     .org     .in  ...         Top-Level Domain (TLD) servers
               │
          example.com                           Authoritative servers (own the zone)
               │
        www.example.com                         Hostname (record)
```
A **FQDN** (fully qualified domain name) ends with a dot: `www.example.com.`

### DNS roles
| Role | Job |
|---|---|
| **Stub resolver** | The small client on your PC; asks the recursive resolver |
| **Recursive resolver (caching resolver)** | Does the work for you: asks around until it finds the answer; caches it. Examples: ISP DNS, 8.8.8.8, 1.1.1.1, your company DNS |
| **Root server** | Knows who runs each TLD |
| **TLD server** | Knows who is authoritative for each domain under it (.com) |
| **Authoritative server** | Holds the real records for a domain (example.com) |
| **Forwarder** | A DNS server that sends queries it can't answer to another resolver |

## 8. How a name is resolved (recursive vs iterative)

![DNS resolution diagram](images/lab4-topology.png)

1. PC checks its **own cache** and the **hosts file**
2. PC sends a **recursive query** to its DNS server (“give me the final answer”)
3. The resolver checks its cache. If not found, it does **iterative queries**: root → TLD → authoritative (each gives a **referral** closer to the answer)
4. The authoritative server returns the IP
5. The resolver **caches** it (for the TTL) and returns it to the PC

| | Recursive query | Iterative query |
|---|---|---|
| Who asks | Client → resolver | Resolver → root/TLD/authoritative |
| Expectation | "Give me the **final answer**" | "Give me the **best info you have** (answer or referral)" |

## 9. DNS record types

| Record | Meaning | Example |
|---|---|---|
| **A** | Name → **IPv4** address | www → 93.184.216.34 |
| **AAAA** | Name → **IPv6** address | www → 2606:2800::1 |
| **CNAME** | **Alias** to another name | blog → www.example.com |
| **MX** | **Mail** servers (with priority; lower = preferred) | 10 mail.example.com |
| **NS** | **Name servers** of a zone | ns1.example.com |
| **PTR** | **IP → name** (reverse lookup, in `in-addr.arpa`) | 34.216.184.93.in-addr.arpa → www |
| **SOA** | Start of Authority: zone info (serial, refresh, TTL, admin) | |
| **TXT** | Text: SPF, DKIM, domain verification | `v=spf1 ...` |
| **SRV** | Service location (host + port): AD, SIP | _ldap._tcp |
| **CAA** | Which CAs may issue certificates | |

### TTL (Time To Live)
How long a record may be cached. A short TTL (60 s) allows fast changes (migrations, failover); a long TTL (1 day) reduces load. **Lower the TTL before a planned change.**

### DNS zones and transfers
- **Forward lookup zone:** names → IPs. **Reverse lookup zone:** IPs → names
- **Primary (master)** holds the editable zone; **secondary (slave)** gets copies by **zone transfer (AXFR/IXFR, TCP 53)**
- Restrict transfers to authorized servers (security)

### DNS on a Cisco device (as a client)
```
ip domain-lookup                       ! use DNS (default on)
ip name-server 8.8.8.8 1.1.1.1
ip domain-name chetan.local
no ip domain-lookup                    ! stop the "Translating..." delay on typos
! Simple DNS server on a router (labs)
ip dns server
ip host WEB1 10.0.0.10
```

### DNS security and modern DNS
| Topic | Note |
|---|---|
| **DNS spoofing / cache poisoning** | Fake answers injected into a resolver cache. Defense: **DNSSEC** |
| **DNS amplification DDoS** | Open resolvers abused with spoofed source IPs. Defense: restrict recursion |
| **DNS tunneling** | Data hidden in DNS queries. Defense: DNS inspection |
| **DoT / DoH** | DNS encrypted over TLS (853) / HTTPS (443) |
| **Split DNS** | Different answers for internal and external users |
| **Anycast DNS** | 8.8.8.8 and root servers use the same IP in many places; the nearest answers |
| **Load balancing / GSLB** | F5 GTM answers DNS queries with the best data center IP |

---

## Key commands

```
! DNS tools
nslookup www.google.com
nslookup -type=MX google.com
nslookup 8.8.8.8
nslookup www.google.com 1.1.1.1     ! use a specific DNS server
dig www.google.com +trace           ! show the full root → TLD → authoritative path
dig -x 8.8.8.8                      ! reverse lookup
dig @8.8.8.8 example.com NS
ipconfig /displaydns
ipconfig /flushdns

! DHCP on the PC
ipconfig /release
ipconfig /renew
ipconfig /all                       ! shows the DHCP server, lease times, DNS

! ARP
arp -a

! Cisco
show ip dhcp binding
show ip dhcp pool
show hosts                          ! DNS cache/entries on the router
show ip arp
```

### Quick troubleshooting flow for "I can't open a website"
1. `ipconfig /all`: do I have an IP, gateway and DNS? (169.254 = DHCP failed) → **DHCP**
2. `ping <gateway>`: works? If not → ARP/VLAN/Layer 1-2
3. `ping 8.8.8.8`: works? If not → routing/NAT/ISP
4. `ping google.com` or `nslookup google.com`: fails but step 3 passed → **DNS**
5. `nslookup google.com 8.8.8.8` works but the default DNS fails → the configured DNS server is the problem
6. All fine but the page doesn't open → Layer 4 to 7 (firewall port 80/443, proxy, certificate)

### Common DNS problems
| Symptom | Cause | Fix |
|---|---|---|
| IP works, name doesn't | DNS server unreachable/wrong | Check the DNS server settings, firewall UDP/TCP 53 |
| Old IP returned | Cached record (TTL) | Flush the cache, wait for the TTL |
| Only some names fail | Missing record, wrong zone, split-DNS issue | `nslookup`, check the zone |
| Slow first load | Slow DNS, many lookups | Test DNS response time |
| Internal names don't resolve over VPN | VPN client not using the internal DNS | Check the DNS suffix/policy |
| Intermittent | One of the DNS servers is down | Test each DNS server |
| Email delivery fails | Missing/wrong MX, SPF, PTR record | `nslookup -type=MX`, check TXT |

---

## Labs

All labs work in **Packet Tracer**, **CML** or **EVE-NG**. Use Wireshark where possible.

### Lab 1: ARP in action (cache, gratuitous and proxy ARP)

**Topology**

<img width="1228" height="540" alt="lab1-topology" src="https://github.com/user-attachments/assets/38160d0b-da1c-44a2-9aa5-bf1c1d7173e2" />


| Device | IP |
|---|---|
| PC1 | 192.168.1.10/24 |
| PC2 | 192.168.1.20/24 |
| R1 | 192.168.1.1/24 |

**Steps**
1. Clear the ARP cache: `arp -d *` on PC1. Start a packet capture on the PC1 link (filter `arp`)
2. `ping 192.168.1.20` from PC1. See the **ARP request (broadcast)** and **ARP reply (unicast)**
3. `arp -a` shows PC2's MAC. On the switch `show mac address-table` shows which port it's on
4. `ping 192.168.1.1` (the router) and look at the router's `show ip arp`
5. **Duplicate IP test:** give a third device 192.168.1.20 and watch gratuitous ARP/duplicate IP warnings and the flipping MAC in `arp -a`
6. **Proxy ARP:** on PC1 set the mask to /16 or remove its gateway, and ping a host in another subnet that R1 can reach. R1 replies with its own MAC (proxy ARP). Then `no ip proxy-arp` on R1 and watch it fail

**Learn:** ARP is broadcast, reply is unicast, only works inside a subnet; proxy ARP and duplicate IPs.

### Lab 2: DHCP server on a router (DORA)

**Setup:** R1 is the DHCP server for 192.168.1.0/24, PCs set to "DHCP".

<img width="1368" height="788" alt="lab2-topology" src="https://github.com/user-attachments/assets/54b64146-27b9-4f23-8ab0-d69bda892bb1" />


**Config (R1)**
```
ip dhcp excluded-address 192.168.1.1 192.168.1.20
ip dhcp pool LAN1
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
 lease 0 8
interface g0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```
**Steps**
1. Boot the PCs; check `ipconfig /all` (IP from .21, gateway, DNS, DHCP server, lease)
2. Capture the **DORA** exchange (filter `bootp` or `dhcp`). Identify the broadcast Discover/Request and the Offer/ACK
3. `show ip dhcp binding` shows the MAC-to-IP mapping
4. Create a **reservation** for one PC (by MAC) and renew: `ipconfig /release` then `ipconfig /renew`
5. Fill the pool (exclude most of it) and see what a new client gets (APIPA 169.254.x.x)
6. `show ip dhcp conflict` after configuring a static PC inside the pool range

**Learn:** DORA, leases, exclusions, reservations and what pool exhaustion looks like.

### Lab 3: DHCP relay (`ip helper-address`)

**Topology**

<img width="1568" height="216" alt="lab3-topology" src="https://github.com/user-attachments/assets/7f42782d-b6f9-46cc-bf23-fab94bcbfc5c" />


| Device | Interface | IP |
|---|---|---|
| R1 | Gi0/0 (clients) | 192.168.10.1/24 |
| R1 | Gi0/1 (to R2) | 10.0.0.1/30 |
| R2 (DHCP server) | Gi0/0 | 10.0.0.2/30 |

**Config**
```
! R2 (server)
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool VLAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
ip route 192.168.10.0 255.255.255.0 10.0.0.1      ! return path to the clients
! R1 (relay)
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 10.0.0.2
```
**Steps**
1. First **without** `ip helper-address`: the PC gets 169.254.x.x
2. Add the helper and renew: the PC gets an address from the pool on R2
3. Capture on the R1-R2 link: the Discover is now a **unicast** from 192.168.10.1 to 10.0.0.2 with **giaddr = 192.168.10.1**
4. Add a second VLAN/pool on R2 and a second SVI/interface on R1 with its own helper; see that **giaddr selects the pool**
5. Remove R2's return route and see what breaks

**Learn:** why relays are needed, how giaddr picks the pool.

### Lab 4: DNS resolution and record types

**Setup:** A DNS server (Packet Tracer DNS service, a Linux VM with BIND/dnsmasq, or Windows Server), plus a client.

<img width="1568" height="680" alt="lab4-topology" src="https://github.com/user-attachments/assets/80e970f6-78cd-4a04-a7e3-7fb17a218b48" />


**Steps**
1. Create records: `www` A 10.0.0.10, `mail` A 10.0.0.20, `portal` CNAME www, MX 10 mail.lab.local, PTR for 10.0.0.10
2. Set the client's DNS to the server. `nslookup www.lab.local`, `nslookup portal.lab.local` (CNAME chain), `nslookup -type=MX lab.local`, `nslookup 10.0.0.10` (reverse)
3. Capture on the client (`dns`): see the **UDP 53** query/response, the record types and the **TTL** value
4. Change the record's IP and check that the client still shows the **old** one until the cache expires. Flush with `ipconfig /flushdns`
5. Stop the DNS server: `ping 10.0.0.10` works but `ping www.lab.local` fails (a classic DNS fault)
6. On a real internet connection run `dig example.com +trace` to see root → TLD → authoritative

**Bonus labs**
- Configure **DHCP + DNS + NAT** together on one router as a home/branch router
- Enable **DHCP snooping** and test with a rogue DHCP server
- Create a **secondary DNS** server and test a zone transfer
- Set up **split DNS**: internal name returns a private IP, external a public one

---

## Interview questions

### ARP

1. **What is ARP?**
   A protocol that maps an IP address to a MAC address within the same broadcast domain.

2. **How does ARP work?**
   The host broadcasts an ARP request ("Who has IP X?"); the owner replies with a unicast ARP reply containing its MAC; the sender caches it.

3. **Is an ARP request unicast or broadcast? And the reply?**
   Request: broadcast (FFFF.FFFF.FFFF). Reply: unicast.

4. **How does a PC send to a different subnet?**
   It ARPs for the default gateway's MAC and sends the frame there, keeping the real destination IP.

5. **What is gratuitous ARP and where is it used?**
   An unsolicited ARP announcing a device's own IP/MAC. Used to detect duplicate IPs and to update caches after failover (HSRP, VRRP, VM migration, NIC teaming).

6. **What is proxy ARP?**
   A router answers ARP requests for hosts on other networks with its own MAC, so hosts without a gateway can reach them. Usually disabled for security.

7. **What is an ARP cache and its timeout?**
   A table of IP-to-MAC mappings. Cisco IOS keeps entries 4 hours by default; hosts keep them for seconds to minutes.

8. **What is ARP spoofing and how do you prevent it?**
   An attacker sends false ARP replies to intercept traffic. Prevent with Dynamic ARP Inspection (with DHCP snooping), port security, static ARP for critical hosts.

9. **How do you see the ARP table?**
   `arp -a` on a PC, `show ip arp` on Cisco.

10. **What does an "Incomplete" ARP entry mean?**
    The router sent ARP requests but got no reply: the host is down, wrong IP, VLAN/L2 problem.

11. **Does ARP cross routers?**
    No. ARP broadcasts stay inside a broadcast domain.

12. **How does IPv6 replace ARP?**
    NDP using ICMPv6 neighbor solicitation and advertisement messages.

### DHCP

13. **What is DHCP and which ports does it use?**
    A protocol that automatically assigns IP settings. UDP 67 (server) and 68 (client).

14. **Explain DORA.**
    Discover (client broadcast), Offer (server proposes), Request (client accepts), Acknowledge (server confirms).

15. **Why are Discover and Request broadcasts?**
    The client has no IP yet; the Request is broadcast so other DHCP servers know which offer was accepted.

16. **What is a lease and when does renewal happen?**
    The time an address is valid. Renewal begins at 50% (T1) with the same server, and at 87.5% (T2) with any server.

17. **What is APIPA?**
    169.254.0.0/16 auto-assigned when no DHCP server responds. A sign of DHCP failure.

18. **What is DHCP relay and why is it needed?**
    Routers don't forward broadcasts. `ip helper-address` on the client-facing interface converts the broadcast into a unicast to the DHCP server in another subnet.

19. **What is giaddr?**
    The relay's interface IP inserted in the DHCP packet; the server uses it to select the correct scope.

20. **What are excluded addresses and reservations?**
    Excluded addresses are not handed out (gateway, servers). Reservations always give a specific device (by MAC) the same IP.

21. **What DHCP options do you know?**
    3 router (gateway), 6 DNS, 15 domain, 42 NTP, 43 vendor-specific (AP/WLC), 66/150 TFTP (phones), 51 lease time, 82 relay agent information.

22. **What is a rogue DHCP server and how do you stop it?**
    An unauthorized server giving wrong settings. Use DHCP snooping with trusted ports.

23. **A PC gets 169.254.x.x. What do you check?**
    Cable/port/VLAN, DHCP server status and scope, relay configuration, snooping trust, firewall/ACL on UDP 67/68.

24. **Clients in a new VLAN don't get an IP. What did you probably forget?**
    The `ip helper-address` on the SVI, or the DHCP scope for that subnet (and the route back to it).

25. **How can you make DHCP redundant?**
    Split scopes (e.g., 80/20), DHCP failover (Windows/ISC), or multiple helper addresses to different servers.

26. **Can a router be both DHCP server and relay?**
    A router can serve some pools locally and relay others on different interfaces, but one interface uses either local pools or a helper.

### DNS

27. **What is DNS? What port does it use?**
    The system that resolves names to IPs. UDP 53 normally; TCP 53 for zone transfers and large responses.

28. **Explain how DNS resolution works.**
    Client checks its cache → asks the recursive resolver → the resolver checks its cache → queries root, then TLD, then the authoritative server → returns and caches the answer.

29. **Recursive vs iterative query?**
    Recursive: the server must return the final answer (client to resolver). Iterative: the server returns the best answer or a referral (resolver to root/TLD/authoritative).

30. **Name the DNS record types.**
    A, AAAA, CNAME, MX, NS, PTR, SOA, TXT, SRV, CAA.

31. **What is the difference between A and CNAME?**
    A maps a name to an IP; CNAME maps a name to another name (an alias).

32. **What is a PTR record?**
    Reverse lookup: IP to name, in the `in-addr.arpa` zone.

33. **What is TTL in DNS?**
    How long a resolver may cache a record. Lower it before planned changes.

34. **What is a root server?**
    The top of the hierarchy. There are 13 root server addresses (a to m), served by hundreds of anycast instances.

35. **Authoritative vs recursive server?**
    Authoritative holds the real records for a zone. Recursive resolves names for clients and caches.

36. **What is a zone transfer?**
    Copying a zone from the primary to a secondary DNS server (AXFR/IXFR) over TCP 53; should be restricted.

37. **When does DNS use TCP?**
    Zone transfers, responses larger than the UDP size, DNSSEC and DNS over TLS.

38. **What is DNSSEC?**
    Digital signing of DNS data to prove authenticity and prevent cache poisoning.

39. **What are DoH and DoT?**
    DNS over HTTPS (443) and DNS over TLS (853): encrypted DNS.

40. **What is split DNS?**
    Internal and external users get different answers (private vs public IP) for the same name.

### Scenarios

41. **A user can ping 8.8.8.8 but can't browse by name. What's wrong and how do you confirm?**
    DNS. `nslookup google.com` fails with the default server but works with `nslookup google.com 8.8.8.8`. Fix the DNS settings (DHCP option) or the DNS server.

42. **After a server's IP changed, some users still reach the old one. Why?**
    Cached DNS (client or resolver) until the TTL expires. Flush caches and reduce the TTL before future changes.

43. **A new employee's PC can't get an IP, others can. What do you check?**
    The port VLAN/status, port security/err-disable, DHCP snooping, pool exhaustion, MAC filtering.

44. **How are DHCP, DNS and ARP involved when a PC opens a website?**
    DHCP gave the IP/gateway/DNS earlier; DNS resolves the name; ARP finds the gateway's MAC (and the next hops use their own ARP).

45. **How would you find out which device has a duplicate IP?**
    `arp -a` to see the flipping MACs, `show mac address-table` to find the switch port of each MAC, OS conflict warnings, `show ip dhcp conflict`.

---

## My notes

Chetan Amminabhavi
