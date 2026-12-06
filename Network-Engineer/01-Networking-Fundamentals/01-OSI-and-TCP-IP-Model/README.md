# OSI Model and TCP/IP Model

## Concepts checklist

- [ ] Why we use layered models
- [ ] The 7 OSI layers, their jobs, PDUs and examples
- [ ] The 4-layer (or 5-layer) TCP/IP model
- [ ] OSI vs TCP/IP comparison
- [ ] Encapsulation and decapsulation
- [ ] Which devices and protocols work at which layer
- [ ] Layer-by-layer troubleshooting
- [ ] Labs 1 to 4 completed

---

## In simple words (read this first)

**Problem:** Sending an email from your laptop to a server in another country involves hundreds of tasks: the app, the encryption, the cable or Wi-Fi, the addressing, the routing. If everything were one big program, nobody could build, fix or improve it.

**Real-life picture: sending a courier parcel.**

| Parcel step | Network idea |
|---|---|
| You write the letter | **Application**: the data you want to send |
| You put it in an envelope and write the address | **Network (IP)**: the destination address |
| The courier company puts it in a box with a tracking label | **Transport (TCP/UDP)**: delivery tracking, ports |
| The truck carries the box on the road | **Physical / Data link**: the actual cable, Wi-Fi, MAC addresses |

Each step does **one job** and trusts the layer below it. That is a **layered model**. It lets many vendors build different pieces that work together.

**One-line summary:** OSI/TCP-IP = a layered "recipe" that splits communication into small jobs, so we can build, understand and troubleshoot networks easily.

**Memory trick (Layer 7 → 1):** **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.
**Layer 1 → 7:** **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way.

---

## 1. The OSI model (7 layers)

OSI = **Open Systems Interconnection**, created by ISO. It is a **reference model** (a theory/teaching tool). The real internet uses TCP/IP, but engineers talk in OSI layers ("it's a Layer 2 issue").

| # | Layer | What it does (simple) | PDU (data unit) | Addressing | Examples |
|---|---|---|---|---|---|
| 7 | **Application** | The interface for apps/users to use the network | Data | - | HTTP, HTTPS, FTP, SMTP, DNS, DHCP, SSH, Telnet, SNMP |
| 6 | **Presentation** | Formats, **encrypts/decrypts**, compresses data | Data | - | TLS/SSL (often placed here), JPEG, ASCII, MPEG |
| 5 | **Session** | **Starts, manages and ends** conversations | Data | - | NetBIOS, RPC, SQL sessions, SIP |
| 4 | **Transport** | **End-to-end delivery**, ports, reliability, flow control | **Segment** (TCP) / **Datagram** (UDP) | **Port number** | TCP, UDP |
| 3 | **Network** | **Logical addressing and routing** between networks | **Packet** | **IP address** | IP, ICMP, OSPF, EIGRP, BGP, IPsec |
| 2 | **Data Link** | Delivery **inside one network**, error detection | **Frame** | **MAC address** | Ethernet, Wi-Fi (802.11), VLAN (802.1Q), STP, ARP*, PPP |
| 1 | **Physical** | Sends raw **bits** as signals | **Bits** | - | Cables, fiber, hubs, repeaters, connectors, Wi-Fi radio |

*ARP is often described as working between Layer 2 and Layer 3.*

### Each layer in more detail

**Layer 7: Application**
- Not the app itself (Chrome), but the **network service the app uses** (HTTP)
- Where users interact with the network

**Layer 6: Presentation**
- **Translation** (different formats), **encryption** (TLS), **compression**
- In real life, TLS spans several layers

**Layer 5: Session**
- Opens, maintains and closes a **session** (dialog) between two apps
- Handles checkpoints and recovery

**Layer 4: Transport**
- **Segmentation:** breaks the data into pieces
- **Ports:** identify which application (80 = web, 443 = HTTPS, 53 = DNS)
- **TCP:** reliable (handshake, acknowledgments, retransmission, flow control)
- **UDP:** fast, no guarantee

**Layer 3: Network**
- **IP addresses** identify devices across networks
- **Routing:** choosing the best path (routers work here)
- Fragmentation, TTL

**Layer 2: Data Link**
- **MAC addresses** identify devices in the **same** network
- Splits into two sub-layers: **LLC** (logical link control) and **MAC** (media access control)
- **Framing:** adds header and trailer with **FCS** (error check)
- Switches work here

**Layer 1: Physical**
- Voltage levels, light pulses, radio waves, cable types, pinouts, speed/duplex
- Cables, connectors, hubs, repeaters, NICs (also L2)

---

## 2. The TCP/IP model

The model the real internet uses. Two versions are taught:

| TCP/IP (4 layers) | TCP/IP (5 layers, common in books) | OSI equivalent | Protocols |
|---|---|---|---|
| **Application** | **Application** | 7, 6, 5 | HTTP, HTTPS, DNS, DHCP, FTP, SSH, SMTP |
| **Transport** | **Transport** | 4 | TCP, UDP |
| **Internet** | **Network** | 3 | IP, ICMP, ARP*, IPsec, routing protocols |
| **Network Access** (Link) | **Data Link** | 2 | Ethernet, Wi-Fi |
| | **Physical** | 1 | Cables, signals |

### OSI vs TCP/IP

| | OSI | TCP/IP |
|---|---|---|
| Layers | 7 | 4 (or 5) |
| Type | Theoretical reference model | Practical, protocols first |
| Developed by | ISO | US Department of Defense (DARPA) |
| Session/Presentation | Separate layers | Merged into the Application layer |
| Used for | Learning, troubleshooting, vendor talk | The actual internet |
| Transport | Connection-oriented and connectionless | TCP and UDP |

---

## 3. Encapsulation and decapsulation

**Encapsulation** = each layer **adds its own header** (and sometimes a trailer) as data moves **down** the stack on the sender.
**Decapsulation** = each layer **removes** its header as data moves **up** the stack on the receiver.

### Sender (going down)

```
Layer 7-5  DATA                                       "GET /index.html"
Layer 4    [TCP header | DATA]                        = SEGMENT (source and destination port)
Layer 3    [IP header | TCP header | DATA]            = PACKET (source and destination IP)
Layer 2    [Eth header | IP | TCP | DATA | FCS]       = FRAME (source and destination MAC)
Layer 1    1010101100101...                           = BITS on the wire
```

### What each header contains
| Layer | Header fields (main) |
|---|---|
| **TCP** | Source port, destination port, sequence number, ACK number, flags, window size |
| **UDP** | Source port, destination port, length, checksum |
| **IP** | Source IP, destination IP, TTL, protocol (6 = TCP, 17 = UDP, 1 = ICMP), header checksum |
| **Ethernet** | Destination MAC, source MAC, EtherType (0x0800 = IPv4, 0x86DD = IPv6, 0x0806 = ARP), VLAN tag, FCS (trailer) |

### Important behavior when a packet crosses a router
| Item | Does it change at each router hop? |
|---|---|
| **Source/destination IP** | **No** (stays the same end to end, unless NAT) |
| **Source/destination MAC** | **Yes** (rewritten at every hop) |
| **TTL** | Decreases by 1 at every hop |
| **Layer 4 ports** | No (unless PAT) |

**Remember:** **IP is end-to-end, MAC is hop-by-hop.**

### Walk-through: PC1 (192.168.1.10) opens a website on a server (10.0.0.10) through R1
1. Application creates an HTTP request
2. TCP adds ports (source 50000, destination 80)
3. IP adds source 192.168.1.10 and destination 10.0.0.10
4. PC1 sees that 10.0.0.10 is **not in its subnet**, so it sends to the **default gateway**. It uses **ARP** to learn R1's MAC
5. Frame: destination MAC = **R1's MAC**, source MAC = PC1's MAC
6. R1 removes the L2 header, looks at the destination IP, picks the route and builds a **new L2 header** (source MAC = R1, destination MAC = server or next hop)
7. The server decapsulates: frame → packet → segment → data → web service

---

## 4. Devices and the layers they work at

| Device | Layer | What it uses to make decisions |
|---|---|---|
| **Hub / Repeater / Cable / Fiber** | **1** | Nothing (repeats bits to all ports) |
| **Switch (L2)** | **2** | **MAC address** table, VLAN |
| **Bridge** | 2 | MAC address |
| **Wireless AP** | 1 and 2 | MAC address, radio |
| **Router** | **3** | **IP address** and routing table |
| **Layer 3 switch** | 2 and 3 | MAC and IP |
| **Firewall (stateful)** | 3 and 4 | IP, port, connection state |
| **Next-generation firewall / WAF / Load balancer (L7)** | **4 to 7** | Application, URL, user, content |
| **Proxy server** | 7 | Application data |
| **NIC** | 1 and 2 | MAC |

### Protocols by layer (quick reference)
| Layer | Protocols |
|---|---|
| 7 | HTTP, HTTPS, FTP, TFTP, SMTP, POP3, IMAP, DNS, DHCP, SNMP, SSH, Telnet, NTP, Syslog, LDAP, RADIUS, TACACS+ |
| 6 | TLS/SSL, MIME, JPEG, MPEG |
| 5 | NetBIOS, RPC, SIP, PPTP |
| 4 | TCP, UDP |
| 3 | IPv4, IPv6, ICMP, IPsec, OSPF, EIGRP, BGP, RIP, IGMP |
| 2 | Ethernet, 802.11, ARP, STP, VLAN 802.1Q, LACP, CDP/LLDP, PPP, HDLC |
| 1 | Ethernet cabling standards (10BASE-T, 1000BASE-T), RS-232, SFP/fiber |

---

## 5. Layers in daily troubleshooting

Use the model to find the problem **layer by layer**.

| Layer | Typical problems | How to check |
|---|---|---|
| **1 Physical** | Cable unplugged/damaged, wrong SFP, bad port, power, speed/duplex mismatch, Wi-Fi signal | Link LEDs, `show interfaces`, `show interfaces status`, CRC/errors, cable tester |
| **2 Data Link** | VLAN mismatch, trunk issue, STP blocking, duplicate MAC, port security, wrong encapsulation | `show vlan`, `show mac address-table`, `show interfaces trunk`, `show spanning-tree` |
| **3 Network** | Wrong IP/mask/gateway, missing route, ACL, NAT, routing protocol down, duplicate IP | `ping`, `traceroute`, `show ip route`, `show ip interface brief`, `arp -a` |
| **4 Transport** | Port blocked by firewall/ACL, service not listening, TCP retransmissions, MTU/MSS issue | `telnet host port`, `nc -zv`, `netstat -an`, Wireshark, firewall logs |
| **5-7 Application** | DNS failure, wrong URL, certificate error, server down, authentication failure | `nslookup`, `curl -v`, browser, application logs |

### Three common approaches
| Approach | How |
|---|---|
| **Bottom-up** | Start at Layer 1 and go up. Good when you suspect physical/basic issues |
| **Top-down** | Start at the application. Good when the issue seems app related |
| **Divide and conquer** | Start in the middle (ping the IP, Layer 3), then go up or down depending on the result |

**Example of divide and conquer:**
- `ping 10.0.0.10` works but the website doesn't open → Layers 1-3 are fine, check Layer 4-7 (port 80/443, firewall, service, DNS)
- `ping 10.0.0.10` fails but `ping 192.168.1.1` (gateway) works → problem past the gateway (routing, ACL, NAT, server)
- Can't ping even the gateway → check Layer 1/2 (cable, VLAN, IP, mask, ARP)

---

## 6. Other useful concepts

### Peer-layer communication
Layer N on the sender "talks to" Layer N on the receiver, using headers (for example TCP on PC1 talks to TCP on the server), even though the data physically goes down and up the stack.

### Connection-oriented vs connectionless
| | Connection-oriented | Connectionless |
|---|---|---|
| Example | TCP | UDP |
| Setup | Handshake first | None |
| Reliability | Acknowledgments, retransmission | Best effort |
| Use | Web, email, file transfer | DNS, VoIP, video, gaming |

### Collision domain vs broadcast domain
| Device | Collision domains | Broadcast domains |
|---|---|---|
| Hub | 1 for all ports | 1 |
| Switch | **1 per port** | 1 per VLAN |
| Router | 1 per interface | **1 per interface** (broadcasts stop at the router) |

### Unicast, broadcast, multicast
| Type | Destination | Example |
|---|---|---|
| **Unicast** | One host | Normal web traffic |
| **Broadcast** | All hosts in the network | ARP request (FFFF.FFFF.FFFF), DHCP discover |
| **Multicast** | A group | OSPF hellos (224.0.0.5), video streaming |
| **Anycast** | The nearest of a group | DNS root servers, 8.8.8.8 |

### MTU and fragmentation
- Standard Ethernet **MTU = 1500 bytes** (payload size of the frame)
- If a packet is bigger than the MTU, it is **fragmented** (or dropped if the **DF bit** is set → ICMP "fragmentation needed")
- **MSS** (TCP) is usually 1460 (1500 - 20 IP - 20 TCP)

---

## Key commands

```
! On a Cisco device
show interfaces g0/0                  ! Layer 1/2 status, errors, speed/duplex
show ip interface brief               ! L1/L3 status
show interfaces status
show mac address-table                ! Layer 2
show arp                              ! L2/L3 mapping (IP to MAC)
show ip route                         ! Layer 3
ping 10.0.0.10
traceroute 10.0.0.10
telnet 10.0.0.10 80                   ! test Layer 4 (TCP port)
show cdp neighbors / show lldp neighbors
```

```
! On a PC (Windows / Linux)
ipconfig /all          or   ip addr
arp -a
ping 8.8.8.8
tracert 8.8.8.8        or   traceroute 8.8.8.8
nslookup google.com
netstat -an
curl -v http://10.0.0.10
```

---

## Labs

All labs work in **Packet Tracer**, **CML** or **EVE-NG** (Wireshark is best for Lab 3).

### Lab 1: See the layers in a simple LAN (Layer 1 and 2)

**Topology**

<img width="1428" height="188" alt="lab1-topology" src="https://github.com/user-attachments/assets/849d15f8-83cf-4725-9e8a-e612bb50b058" />


| Device | IP address |
|---|---|
| PC1 | 192.168.1.10/24 |
| PC2 | 192.168.1.20/24 |

**Steps**
1. Connect both PCs to SW1 and configure the IPs
2. `ping 192.168.1.20` from PC1
3. On PC1 run `arp -a`: see the MAC address of PC2 (**ARP = IP to MAC**)
4. On SW1 run `show mac address-table` and see which port each MAC is on
5. Use the Packet Tracer **simulation mode**: send a ping and open each packet to see the **OSI layers (1 to 7)** for each device at each step

**Learn:** a switch uses **MAC addresses (Layer 2)**; ARP translates IP to MAC; the same-network traffic doesn't need a router.

### Lab 2: Encapsulation across a router (Layer 3)

**Topology**

<img width="1568" height="186" alt="lab2-topology" src="https://github.com/user-attachments/assets/ddbc3b13-faa6-4a01-9de4-e67d0875dae8" />


| Device | Interface | IP address |
|---|---|---|
| PC1 | NIC | 192.168.1.10/24, gateway 192.168.1.1 |
| R1 | Gi0/0 / Gi0/1 | 192.168.1.1/24 / 10.0.0.1/24 |
| Server | NIC | 10.0.0.10/24, gateway 10.0.0.1 |

**Steps**
1. Configure the IPs. `ping 10.0.0.10` from PC1
2. Use simulation mode (or Wireshark on each link) to open the same ICMP packet **before and after R1**
3. Fill in this table:

| Field | Link PC1-R1 | Link R1-Server |
|---|---|---|
| Source IP | 192.168.1.10 | 192.168.1.10 (**same**) |
| Destination IP | 10.0.0.10 | 10.0.0.10 (**same**) |
| Source MAC | PC1 | **R1 Gi0/1** (changed) |
| Destination MAC | **R1 Gi0/0** | Server (changed) |
| TTL | 128 (or 64) | one less |

4. Run `traceroute 10.0.0.10`: R1 is hop 1 (TTL expires)

**Learn:** **IP is end to end, MAC changes hop by hop**, and TTL decreases at each router.

### Lab 3: Look inside packets with Wireshark (Layers 2 to 7)

**Topology**

<img width="1392" height="236" alt="lab3-topology" src="https://github.com/user-attachments/assets/d71eadfe-6c57-4f75-843a-62d8270c930a" />


**Steps**
1. Start a Wireshark capture on PC1's interface (in EVE-NG/CML use the link capture)
2. Do these actions one by one and use these display filters:

| Action | Filter | What you will see |
|---|---|---|
| Ping the server | `icmp` | ICMP echo request/reply (Layer 3) |
| ARP resolution | `arp` | ARP request (broadcast) and reply (unicast) |
| Open a web page | `tcp.port == 80` | TCP handshake, then HTTP GET (Layer 4 and 7) |
| DNS lookup | `dns` | UDP port 53 query/response |
| DHCP | `bootp` | DORA messages (UDP 67/68) |

3. Click a packet and expand **Frame → Ethernet → IP → TCP → HTTP**. Each section = one layer's header
4. Find: source/destination MAC, IP, TTL, protocol number, ports, TCP flags

**Learn:** encapsulation is real and visible, and each layer's header holds the fields shown in section 3.

### Lab 4: Layer-by-layer troubleshooting

**Topology**

<img width="1568" height="156" alt="lab4-topology" src="https://github.com/user-attachments/assets/c712cec0-2d44-4a9c-b308-dee52645f87a" />


**Setup:** break the network on purpose, one fault at a time, and find it with the model.

| Fault to create | Layer | Symptom | How you find it |
|---|---|---|---|
| `shutdown` PC1's switch port or unplug the cable | 1 | Link is down | LED off, `show interfaces status` |
| Put PC1's port in the wrong VLAN | 2 | Can't ping the gateway | `show vlan brief`, `show mac address-table` |
| Wrong default gateway on PC1 | 3 | Local ping works, other networks fail | `ipconfig`, `ping gateway` |
| Remove the route on R1 or add an ACL | 3 | Ping fails beyond R1 | `show ip route`, `show access-lists` |
| Block TCP 80 with an ACL, keep ICMP | 4 | Ping works, web fails | `telnet 10.0.0.10 80` |
| Wrong DNS server | 7 | IP works, names don't | `nslookup` |

For each fault: write the symptom, which command found it, which layer it was and the fix.

**Bonus labs**
- Capture a **TCP handshake** and see SYN, SYN/ACK and ACK
- Use `ping -f -l 1472` (Windows) to find the MTU and see fragmentation
- Compare broadcast and unicast in Wireshark (ARP request vs reply)
- Draw the OSI layers for a real web request on a whiteboard

---

## Interview questions

### OSI model

1. **What is the OSI model? Why is it used?**
   A 7-layer reference model that splits network communication into functions. It standardizes design and makes troubleshooting easier (each layer has one job).

2. **Name the 7 layers.**
   Physical, Data Link, Network, Transport, Session, Presentation, Application (1 to 7).

3. **What is the PDU at each layer?**
   Layer 7-5: data; 4: segment (TCP) / datagram (UDP); 3: packet; 2: frame; 1: bits.

4. **Which layer handles IP addresses? MAC addresses? Port numbers?**
   Network (3), Data Link (2), Transport (4).

5. **At which layers do a switch, a router and a hub work?**
   Switch: Layer 2. Router: Layer 3. Hub: Layer 1.

6. **What is a Layer 3 switch?**
   A switch that can also route between VLANs/subnets using IP (SVIs), working at Layers 2 and 3.

7. **At which layer does a firewall work?**
   A stateful firewall at Layers 3-4; a next-generation firewall up to Layer 7 (application/user/content).

8. **What does the Presentation layer do?**
   Data formatting, translation, encryption/decryption and compression (for example TLS).

9. **What does the Session layer do?**
   Establishes, manages and terminates sessions between applications.

10. **What are the two sub-layers of the Data Link layer?**
    LLC (Logical Link Control) and MAC (Media Access Control).

11. **What is the difference between a segment, a packet and a frame?**
    Segment = Layer 4 (TCP header + data). Packet = Layer 3 (IP header + segment). Frame = Layer 2 (Ethernet header + packet + FCS).

12. **In which layer is a "ping" working?**
    ICMP is a Layer 3 protocol (carried inside IP). So ping tests up to Layer 3.

13. **In which layer does TLS/SSL work?**
    Commonly shown at Layer 6 (Presentation), though it really sits between the application and transport layers.

14. **Where does ARP fit?**
    It maps IP (Layer 3) to MAC (Layer 2), so it is described as Layer 2 or "2.5".

### TCP/IP model

15. **How many layers does the TCP/IP model have? Name them.**
    Four: Application, Transport, Internet, Network Access (five if Physical and Data Link are separated).

16. **OSI vs TCP/IP differences?**
    OSI is a 7-layer theoretical model; TCP/IP is a 4-layer practical model with Application covering OSI layers 5-7 and Network Access covering layers 1-2.

17. **Which one is used on the internet?**
    TCP/IP. OSI is used for teaching and talking about layers.

### Encapsulation

18. **What is encapsulation?**
    Each layer adds its header (and trailer at Layer 2) to the data as it goes down the stack.

19. **What is decapsulation?**
    The receiver removes the headers layer by layer as the data goes up.

20. **What changes when a packet passes through a router?**
    The Layer 2 header (source and destination MAC) and the TTL (decrement). The IP addresses and ports stay the same (unless NAT/PAT).

21. **Is the source IP changed when a packet crosses a router?**
    No, except when NAT is applied.

22. **What does a PC do when the destination is in another subnet?**
    It sends the frame to the default gateway's MAC address (found by ARP), with the destination IP still being the real destination.

23. **What is the EtherType field?**
    A Layer 2 field that says which Layer 3 protocol is inside (0x0800 IPv4, 0x86DD IPv6, 0x0806 ARP).

24. **What is the IP protocol field?**
    Identifies the Layer 4 protocol inside the packet: 6 = TCP, 17 = UDP, 1 = ICMP, 89 = OSPF, 50 = ESP.

### Devices and domains

25. **Collision domain vs broadcast domain?**
    A collision domain is where frames can collide (each switch port is its own). A broadcast domain is where a broadcast is received (a VLAN or router interface).

26. **How many collision and broadcast domains does a switch with 24 ports, all in one VLAN, have?**
    24 collision domains, 1 broadcast domain.

27. **What does a router do with broadcasts?**
    It doesn't forward them, so routers separate broadcast domains.

28. **Hub vs switch vs router?**
    Hub repeats bits to all ports (L1). Switch forwards frames by MAC to the right port (L2). Router forwards packets between networks by IP (L3).

29. **What are unicast, multicast, broadcast and anycast?**
    One-to-one, one-to-many (group), one-to-all (in the network), and one-to-nearest (of a group).

30. **What is MTU? What happens if a packet is larger?**
    The largest payload on a link (1500 bytes for Ethernet). Larger packets are fragmented, or dropped if DF is set (with an ICMP "fragmentation needed" message).

### Troubleshooting

31. **How do you troubleshoot using the OSI model?**
    Choose bottom-up, top-down or divide and conquer. Check physical link, VLAN/MAC, IP/gateway/routes, ports/firewall, then application/DNS.

32. **A user can ping 8.8.8.8 but can't open google.com. Which layer?**
    The Application layer, most likely DNS. Check DNS settings, `nslookup`.

33. **A user can't ping anyone, even the gateway. What do you check?**
    Layer 1 (cable, port, link LED), Layer 2 (VLAN, port security, trunk, STP), then IP, mask and gateway.

34. **Ping works but a web application doesn't. Which layers are OK?**
    Layers 1-3 are fine. Check Layer 4 (port blocked, service not listening, firewall/ACL), and Layer 7 (application, certificate).

35. **Which tool is used to test a TCP port?**
    `telnet host port`, `nc -zv host port`, `Test-NetConnection` (PowerShell), or nmap.

36. **How do you see which layer 2 neighbors a Cisco device has?**
    `show cdp neighbors` or `show lldp neighbors`.

37. **What are CRC errors and which layer do they point to?**
    Frame check sequence failures, indicating Layer 1/2 problems (bad cable, duplex mismatch, EMI).

38. **Speed/duplex mismatch: what are the symptoms?**
    Slow performance, late collisions, CRC errors, and many input errors on one side.

39. **If a switch's port is up/up but a PC can't communicate, which layer is the problem likely to be?**
    Layer 2 (VLAN, port security, STP) or Layer 3 (IP/mask/gateway), since Layer 1 is fine.

40. **Explain what happens end-to-end when you type a URL in a browser.**
    DNS resolves the name (UDP 53) → the PC checks if the destination is local (subnet mask) → ARP for the gateway → TCP 3-way handshake → TLS handshake (for HTTPS) → HTTP request → the server responds → TCP closes. Each step maps to OSI layers.

---

## My notes

Chetan Amminabhavi
