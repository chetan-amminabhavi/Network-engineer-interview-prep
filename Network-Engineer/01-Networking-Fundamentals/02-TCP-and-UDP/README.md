# TCP and UDP

## Concepts checklist

- [ ] What the Transport layer does (ports, segments)
- [ ] TCP: reliable, connection-oriented
- [ ] TCP 3-way handshake and 4-way termination
- [ ] TCP flags, sequence and acknowledgment numbers
- [ ] Windowing, flow control, congestion control
- [ ] Retransmission and timers
- [ ] UDP: fast, connectionless
- [ ] TCP vs UDP comparison
- [ ] Port numbers (well-known ports table)
- [ ] MTU, MSS and fragmentation
- [ ] Troubleshooting TCP/UDP issues
- [ ] Labs 1 to 4 completed

---

## In simple words (read this first)

IP gets a packet to the right **computer**. But a computer runs many applications at once (browser, email, Teams). The **Transport layer** decides **which application** gets the data (using **port numbers**) and **how carefully** it is delivered.

**Real-life picture:**

| | **TCP** | **UDP** |
|---|---|---|
| Like | **Registered courier / phone call** | **Postcard / radio broadcast** |
| How | You call, the other person says "hello", you talk, they confirm they heard, you say goodbye | You just send the postcard and hope it arrives |
| Delivery | **Guaranteed, in order** (lost parts are re-sent) | **Not guaranteed**, may be lost or out of order |
| Speed | Slower (extra checks) | **Faster, lightweight** |
| Used for | Web, email, file transfer, SSH | Video calls, DNS, gaming, streaming |

**One-line summary:** TCP = careful and reliable. UDP = fast and simple. Ports tell which application receives the data.

---

## 1. Ports

- A **port** is a 16-bit number (**0 to 65535**) identifying an application/service on a device
- **IP address + port** = a **socket** (for example `10.0.0.10:443`)
- A connection is identified by **5 values:** source IP, source port, destination IP, destination port, protocol

### Port ranges
| Range | Name | Used for |
|---|---|---|
| **0 to 1023** | **Well-known (system) ports** | Standard services (HTTP 80, SSH 22) |
| **1024 to 49151** | **Registered ports** | Applications (MySQL 3306, RDP 3389) |
| **49152 to 65535** | **Dynamic / ephemeral ports** | Temporary **source ports** chosen by the client |

When your browser opens a website: source port = random (for example 51234), destination port = 443.

### Common port numbers (must know)
| Port | Protocol | TCP/UDP | Use |
|---|---|---|---|
| 20, 21 | FTP (data, control) | TCP | File transfer |
| 22 | **SSH** / SFTP / SCP | TCP | Secure remote access |
| 23 | Telnet | TCP | Insecure remote access |
| 25 | SMTP | TCP | Send email (server to server) |
| 53 | **DNS** | **UDP** (and TCP) | Name resolution (TCP for zone transfers, big replies) |
| 67, 68 | **DHCP** | UDP | Server, client |
| 69 | TFTP | UDP | Simple file transfer (device configs/IOS) |
| 80 | **HTTP** | TCP | Web |
| 110 | POP3 | TCP | Receive email |
| 123 | **NTP** | UDP | Time sync |
| 137-139 | NetBIOS | UDP/TCP | Windows legacy |
| 143 | IMAP | TCP | Receive email |
| 161, 162 | **SNMP** (poll, trap) | UDP | Monitoring |
| 179 | **BGP** | TCP | Routing |
| 389 | LDAP | TCP/UDP | Directory |
| 443 | **HTTPS** | TCP (and UDP for QUIC/HTTP3) | Secure web |
| 445 | SMB | TCP | Windows file sharing |
| 465, 587 | SMTPS / submission | TCP | Secure email send |
| 500 | **IKE** (IPsec) | UDP | VPN key exchange |
| 514 | **Syslog** | UDP | Logging |
| 520 | RIP | UDP | Routing |
| 636 | LDAPS | TCP | Secure LDAP |
| 993, 995 | IMAPS, POP3S | TCP | Secure email |
| 1645, 1646 / 1812, 1813 | **RADIUS** | UDP | AAA |
| 49 | **TACACS+** | TCP | AAA |
| 1433 | MS SQL | TCP | Database |
| 1521 | Oracle | TCP | Database |
| 3306 | MySQL | TCP | Database |
| 3389 | **RDP** | TCP | Remote Desktop |
| 4500 | IPsec NAT-T | UDP | VPN through NAT |
| 5060, 5061 | SIP | UDP/TCP | VoIP signaling |
| 5432 | PostgreSQL | TCP | Database |
| 8080 | HTTP alternate | TCP | Proxy/web app |

**OSPF, EIGRP** and **ICMP** don't use TCP/UDP ports (IP protocol numbers 89, 88 and 1). **BGP** uses TCP 179. **GRE** is protocol 47, **ESP** is 50, **AH** is 51.

---

## 2. TCP (Transmission Control Protocol)

**Features**
| Feature | Meaning |
|---|---|
| **Connection-oriented** | A connection is set up (handshake) before data |
| **Reliable** | Lost data is detected and re-sent |
| **Ordered** | Sequence numbers put data back in order |
| **Flow control** | Receiver tells the sender how much it can handle (window) |
| **Congestion control** | Sender slows down when the network is congested |
| **Error checking** | Checksum |
| **Full duplex** | Both sides send at once |

### TCP header (20 bytes minimum)
| Field | Size | Meaning |
|---|---|---|
| Source port | 16 bits | Sender's port |
| Destination port | 16 bits | Receiver's service |
| **Sequence number** | 32 bits | Position of the first byte in this segment |
| **Acknowledgment number** | 32 bits | The **next byte expected** |
| Header length | 4 bits | |
| **Flags** | 9 bits | SYN, ACK, FIN, RST, PSH, URG... |
| **Window size** | 16 bits | How many bytes the receiver can accept now |
| Checksum | 16 bits | Error check |
| Urgent pointer | 16 bits | Rarely used |
| Options | variable | MSS, window scale, SACK, timestamps |

### TCP flags
| Flag | Meaning |
|---|---|
| **SYN** | **Synchronize**: start a connection (sync sequence numbers) |
| **ACK** | **Acknowledge**: confirms received data |
| **FIN** | **Finish**: gracefully close |
| **RST** | **Reset**: abort the connection immediately (error, port closed, firewall) |
| **PSH** | Push: deliver data to the application now |
| **URG** | Urgent data |
| ECE, CWR | Congestion notification |

---

## 3. TCP 3-way handshake (opening a connection)

```
Client                              Server (listening on port 80)
  | ---- SYN, seq=100 -------------->  |   1. "I want to connect. My start number is 100"
  | <--- SYN+ACK, seq=500, ack=101 --  |   2. "OK. My number is 500. I expect your 101 next"
  | ---- ACK, ack=501 -------------->  |   3. "Got it. I expect your 501 next"
  |         ESTABLISHED                |
```
Simple version: **SYN → SYN/ACK → ACK** (the "Hello, hello back, OK" of a phone call).

- The server must be **listening** on the port, otherwise it replies with **RST**
- Initial sequence numbers (ISN) are random (security)
- Options like **MSS** are agreed in the SYN packets

### SYN states (what netstat shows)
| State | Meaning |
|---|---|
| LISTEN | Server waiting for connections |
| SYN_SENT | Client sent SYN, waiting |
| SYN_RECEIVED | Server got SYN, sent SYN/ACK |
| ESTABLISHED | Connection open |
| FIN_WAIT, CLOSE_WAIT, TIME_WAIT | Closing states |

### SYN flood attack
An attacker sends many SYNs and never completes the handshake, filling the server's table. Defenses: **SYN cookies**, SYN rate limits, firewall protection.

---

## 4. TCP 4-way termination (closing a connection)

```
Client                              Server
  | ---- FIN, ACK ----------------->   |   1. "I'm finished sending"
  | <--- ACK ------------------------  |   2. "OK" (server may still send data)
  | <--- FIN, ACK -------------------  |   3. "I'm finished too"
  | ---- ACK ---------------------->   |   4. "OK" → client waits in TIME_WAIT then closes
```
- Each direction is closed separately (so 4 steps; sometimes 3 if combined)
- **RST** is an abrupt close (no handshake)
- **TIME_WAIT** (about 30 to 120 s) ensures the last ACK arrives

---

## 5. Sequence and acknowledgment numbers (reliability)

- Every **byte** has a sequence number
- The receiver sends an **ACK = next byte it expects**
- Example: Client sends bytes 101 to 600 (500 bytes), the server replies ACK=601
- If a segment is lost, the receiver keeps sending the **same ACK** (duplicate ACKs). After **3 duplicate ACKs** the sender **fast-retransmits** the missing segment
- If no ACK arrives before the **retransmission timeout (RTO)**, the sender re-sends
- **SACK** (selective acknowledgment) lets the receiver tell exactly which pieces arrived

---

## 6. Flow control: windowing

**Problem:** A fast sender could overwhelm a slow receiver.

**Solution, TCP window:** The receiver tells the sender in every ACK how much data it can still accept (**window size**). The sender can send up to that amount **without waiting** for an ACK.

- **Sliding window:** as ACKs arrive, the window slides forward
- **Window size = 0:** receiver is full, sender stops (zero window)
- **Window scaling** (option) allows windows bigger than 64 KB (needed on fast and long links)
- **Throughput limit:** `throughput ≈ window size ÷ round-trip time (RTT)`. A high-latency link (long RTT) needs a larger window

---

## 7. Congestion control

**Flow control** protects the **receiver**; **congestion control** protects the **network**.

| Mechanism | What it does |
|---|---|
| **Slow start** | Starts with a small congestion window (cwnd), **doubles** every RTT until a limit |
| **Congestion avoidance** | After the threshold, grows slowly (+1 per RTT) |
| **On packet loss** | The window is reduced (halved or reset) and the cycle restarts |
| **Fast retransmit / fast recovery** | Quick response to 3 duplicate ACKs |
| **ECN** | Routers mark packets instead of dropping them |

Modern variants: **CUBIC** (Linux default), **BBR** (Google), **Reno**.

Symptom: after packet loss on a WAN, a single TCP download may be slow even on a fast link, as the window shrinks.

---

## 8. UDP (User Datagram Protocol)

| Feature | UDP |
|---|---|
| Connection | **None** (no handshake) |
| Reliability | **None**: no acknowledgments, no retransmission |
| Ordering | Not guaranteed |
| Flow/congestion control | None |
| Header | **8 bytes** only (source port, destination port, length, checksum) |
| Speed | Fast, low overhead |
| Use | Where speed matters more than perfection, or where the **application handles reliability** |

**Typical UDP uses:** DNS queries, DHCP, TFTP, SNMP, syslog, NTP, VoIP (RTP), video streaming, online games, VPN (IPsec, WireGuard), QUIC/HTTP3.

**Why UDP for voice?** A re-sent word that arrives 2 seconds late is useless. It is better to skip it.

---

## 9. TCP vs UDP

| Feature | **TCP** | **UDP** |
|---|---|---|
| Connection | Connection-oriented (3-way handshake) | Connectionless |
| Reliability | Reliable (ACK, retransmit) | Unreliable (best effort) |
| Ordering | In order | No ordering |
| Speed | Slower | Faster |
| Header size | 20 to 60 bytes | 8 bytes |
| Flow/congestion control | Yes | No |
| Error checking | Checksum + retransmission | Checksum only (optional in IPv4) |
| Broadcast/multicast | No (unicast only) | **Yes** |
| Examples | HTTP, HTTPS, FTP, SSH, SMTP, BGP | DNS, DHCP, TFTP, SNMP, VoIP, NTP |
| IP protocol number | **6** | **17** |

### Why does DNS use UDP (and sometimes TCP)?
- Small query/reply fits one packet, so UDP is quicker (no handshake)
- Uses **TCP** for big replies (over 512 bytes without EDNS), zone transfers (AXFR) and DNSSEC/DoT

---

## 10. MTU, MSS and fragmentation

| Term | Meaning |
|---|---|
| **MTU** | Maximum size of an IP packet on a link (Ethernet: **1500**) |
| **MSS** | Maximum TCP **payload** per segment = MTU - 20 (IP) - 20 (TCP) = **1460** |
| **Fragmentation** | Splitting a packet that is larger than the MTU. Costly |
| **DF bit** | "Don't Fragment" flag. If set and the packet is too big → dropped + ICMP "fragmentation needed" |
| **Path MTU Discovery (PMTUD)** | The sender finds the smallest MTU on the path using DF + ICMP |

### Typical problem: tunnels/VPN reduce the MTU
GRE (24 bytes overhead), IPsec (50 to 70 bytes), VXLAN (50 bytes). If ICMP is **blocked**, PMTUD fails → **large packets disappear (black hole)** while small ones (ping, login) work. Symptom: "can connect to the site but pages hang", or SSH logs in but freezes when running a large command output.

**Fix:** lower the MTU or **clamp the MSS** on the router:
```
interface g0/1
 ip mtu 1400
 ip tcp adjust-mss 1360
```
Test the path MTU: `ping 10.0.0.10 -f -l 1472` (Windows) / `ping -M do -s 1472 10.0.0.10` (Linux).

---

## 11. Stateful vs stateless and ports in firewalls/ACLs

- A **stateful firewall** tracks TCP connections (SYN, SYN/ACK, ACK). Return traffic is allowed automatically
- A **standard ACL** (stateless) doesn't know the connection. You need to allow both directions or use the `established` keyword (TCP ACK or RST bit set):
```
ip access-list extended FROM-INTERNET
 permit tcp any any established     ! return traffic of connections started inside
 deny ip any any
```
- UDP has no "established" state, so stateful devices keep a **UDP flow timer** (for example 30 s to 3 min)
- Common ACL port matching: `permit tcp any host 10.0.0.10 eq 443`, `eq`, `neq`, `gt`, `lt`, `range 20 21`

---

## Key commands

```
! Windows
netstat -an                           ! open ports and states (LISTENING, ESTABLISHED)
netstat -ano | findstr :443           ! with process ID
Test-NetConnection 10.0.0.10 -Port 443   ! PowerShell: test a TCP port
telnet 10.0.0.10 80
tracert -d 10.0.0.10

! Linux
ss -tulpn                             ! listening TCP/UDP ports and processes
ss -tan state established
nc -zv 10.0.0.10 443                  ! test a TCP port
nc -zuv 10.0.0.10 53                  ! test a UDP port (less reliable)
tcpdump -i eth0 'tcp port 80'
curl -v https://10.0.0.10

! Cisco
telnet 10.0.0.10 443                  ! quick TCP port test
show tcp brief
show ip sockets
show access-lists                     ! counters per ACL line
show ip nat translations              ! source ports in PAT
```

### Wireshark display filters
```
tcp.flags.syn == 1 && tcp.flags.ack == 0     ! SYN packets (new connections)
tcp.flags.reset == 1                         ! resets
tcp.analysis.retransmission                  ! retransmissions
tcp.analysis.zero_window                     ! receiver full
tcp.port == 443
udp.port == 53
```

### Troubleshooting checklist
1. **Is the port open?** Use `telnet`/`nc`/`Test-NetConnection` from the client
2. **Is the service listening?** `ss -tulpn` / `netstat -an` on the server (LISTEN)
3. **Firewall/ACL blocking?** Check ACL counters, firewall logs, security groups
4. **Connection refused (RST)** = nothing listening, or a firewall rejecting. **Timeout (no reply)** = packets dropped (firewall drop, routing, wrong IP)
5. **Slow transfers:** high RTT, small window, packet loss (retransmissions in Wireshark), duplex mismatch
6. **Large packets fail, small work:** MTU/MSS issue (tunnel, VPN), ICMP blocked
7. **Asymmetric routing:** SYN goes via one path, SYN/ACK returns via another (stateful firewall drops it)
8. **NAT/PAT exhaustion:** too many connections from one inside IP, port exhaustion
9. **UDP apps failing:** firewall blocks UDP, no stateful tracking for the reply, application-level timeout
10. **SYN flood / many half-open connections:** check `netstat` for SYN_RECEIVED counts

---

## Labs

All labs work in **Packet Tracer** (simulation mode), **CML** or **EVE-NG**, with **Wireshark** for packet details.

### Lab 1: Watch the TCP handshake and close

**Diagram (what you should see)**

<img width="1050" height="1322" alt="lab1-topology" src="https://github.com/user-attachments/assets/3881f340-795e-43b7-ba92-fcc3d00ad286" />


**Steps**
1. Connect a client and a web server (or a Linux VM running `python3 -m http.server 80`)
2. Start Wireshark on the client. Filter: `tcp.port == 80`
3. Open the page (or `curl http://10.0.0.10`)
4. Identify: **SYN, SYN/ACK, ACK**, then the HTTP GET, ACKs, and the **FIN/ACK** exchange at the end
5. Click the packets and note: sequence number, ACK number, window size, flags, MSS option
6. Right-click a packet → **Follow → TCP Stream** to see the whole conversation
7. Try connecting to a **closed port** (for example port 81): see **SYN → RST/ACK** (connection refused)

**Learn:** the handshake, how ACK = sequence + data length, and how RST looks.

### Lab 2: Ports, ACLs and the "established" keyword

**Topology**

<img width="1568" height="260" alt="lab2-topology" src="https://github.com/user-attachments/assets/465d0a47-8654-4ff9-8547-8faa48540cb0" />


| Device | IP |
|---|---|
| PC1 | 192.168.1.10/24 |
| R1 | Gi0/0 192.168.1.1, Gi0/1 10.0.0.1 |
| Server | 10.0.0.10/24 (HTTP 80, HTTPS 443, DNS 53, SSH 22) |

**Config (R1)**
```
ip access-list extended TO-SERVER
 permit tcp 192.168.1.0 0.0.0.255 host 10.0.0.10 eq 80
 permit tcp 192.168.1.0 0.0.0.255 host 10.0.0.10 eq 443
 permit udp 192.168.1.0 0.0.0.255 host 10.0.0.10 eq 53
 permit icmp 192.168.1.0 0.0.0.255 host 10.0.0.10
 deny ip any any log
interface g0/0
 ip access-group TO-SERVER in
```
**Steps**
1. Test HTTP (works), HTTPS (works), SSH (`telnet 10.0.0.10 22` fails), ping (works)
2. `show access-lists`: see the counters increase per line, and the **denied SSH attempts** with the log
3. Add a second ACL on Gi0/1 (in direction from the server): `permit tcp host 10.0.0.10 eq 80 192.168.1.0 0.0.0.255 established`
4. Try changing the rule to remove `established` and see what breaks for a stateless ACL

**Learn:** port-based filtering, stateless vs stateful, and reading ACL hit counters.

### Lab 3: TCP vs UDP side by side

**Topology**

<img width="1094" height="312" alt="lab3-topology" src="https://github.com/user-attachments/assets/7c84fe99-e918-4495-af6d-2daec69fc19d" />


**Steps**
1. On the server (Linux) start a TCP listener and a UDP listener:
   `nc -l -p 5000` (TCP) and `nc -u -l -p 5001` (UDP)
2. From the client: `nc 10.0.0.10 5000` (TCP) and `nc -u 10.0.0.10 5001` (UDP). Type messages
3. Capture and compare: TCP has a handshake, ACK for each message; UDP just sends a datagram with **no handshake and no ACK**
4. Stop the UDP server and send again: the client gets **no error** (or an ICMP port unreachable). Stop the TCP server: **connection refused**
5. Add packet loss (Linux: `tc qdisc add dev eth0 root netem loss 10%`) and send a file with TCP (`scp`, `curl`) and UDP: TCP completes (with retransmissions), UDP loses data

**Learn:** the real difference in behavior, and why UDP needs application-level reliability.

### Lab 4: MTU, MSS and the "big packets fail" problem

**Topology**

<img width="1568" height="212" alt="lab4-topology" src="https://github.com/user-attachments/assets/8669864d-7f40-4b12-b7a5-610522d91b5b" />


**Steps**
1. Set the R1 Gi0/1 interface `ip mtu 1400` (simulating a tunnel)
2. From PC1: `ping 10.0.0.10 -f -l 1472` fails ("needs to be fragmented but DF set"), `-l 1372` works. This finds the path MTU
3. Open a big web page or `scp` a big file: if ICMP is blocked by an ACL, the transfer **hangs** (black hole)
4. Fix 1: allow ICMP type 3 code 4 (fragmentation needed)
5. Fix 2: **clamp the MSS** on R1: `ip tcp adjust-mss 1360` on the interface and re-test
6. In Wireshark, check the **MSS value in the SYN** packet before and after the change

**Learn:** the DF bit, PMTUD, why tunnels/VPNs cause hangs, and the MSS clamp solution.

**Bonus labs**
- Capture a **SYN flood** with hping3 in a lab and watch SYN_RECEIVED states on the server
- Use `iperf3` to measure TCP throughput and see how latency (`tc netem delay 100ms`) reduces it, then raise the window
- Capture DNS over UDP and force TCP DNS with `dig +tcp`
- Test **TCP retransmissions** by dropping a link briefly

---

## Interview questions

### Basics

1. **What does the Transport layer do?**
   End-to-end delivery between applications: ports, segmentation, and (for TCP) reliability, flow and congestion control.

2. **What is a port number? What is its range?**
   A 16-bit number identifying an application/service. 0 to 65535 (0-1023 well-known, 1024-49151 registered, 49152-65535 dynamic).

3. **What is a socket?**
   An IP address plus a port, such as 10.0.0.10:443.

4. **How is a connection uniquely identified?**
   By the 5-tuple: source IP, source port, destination IP, destination port, protocol.

5. **What are the port numbers for HTTP, HTTPS, SSH, Telnet, DNS, DHCP, SNMP, BGP, RDP, FTP, SMTP, NTP, TFTP, syslog?**
   80, 443, 22, 23, 53, 67/68, 161/162, 179, 3389, 20/21, 25, 123, 69, 514.

6. **Which of these use UDP?**
   DNS (mostly), DHCP, TFTP, SNMP, NTP, syslog, RADIUS, IKE (500), RIP (520), VoIP/RTP.

7. **What source port does a client use?**
   A random ephemeral port (typically 49152-65535, depending on the OS).

### TCP

8. **Explain the TCP 3-way handshake.**
   SYN (client wants a connection) → SYN/ACK (server agrees) → ACK (client confirms). Then the connection is established.

9. **Why three steps and not two?**
   Both sides must confirm that they can send and receive and agree on starting sequence numbers. Two steps would not confirm the server's number to the client.

10. **How is a TCP connection closed?**
    4-way: FIN, ACK, FIN, ACK (each side closes its direction). RST is an abrupt close.

11. **What are the TCP flags?**
    SYN, ACK, FIN, RST, PSH, URG (plus ECE, CWR).

12. **What does RST mean?**
    Reset: the connection is refused/aborted (port closed, no such connection, firewall, or an error).

13. **What are the sequence and acknowledgment numbers?**
    The sequence number identifies the first byte of the data in a segment. The ACK number is the next byte expected by the receiver.

14. **How does TCP provide reliability?**
    Sequence numbers, ACKs, retransmission on timeout or on 3 duplicate ACKs, checksums.

15. **What is the TCP window?**
    The amount of data the receiver can accept before the sender must wait for an ACK. It implements flow control.

16. **What is window scaling?**
    A TCP option allowing windows larger than 64 KB, needed on high bandwidth-delay links.

17. **What is the difference between flow control and congestion control?**
    Flow control protects the receiver (receive window). Congestion control protects the network (congestion window, slow start).

18. **Explain slow start.**
    TCP begins with a small congestion window and doubles it each RTT until loss or a threshold, then grows slowly.

19. **What is a TCP retransmission? What causes many of them?**
    Re-sending of lost segments. Caused by packet loss, congestion, bad links, duplex mismatches, or overloaded devices.

20. **What is the TIME_WAIT state?**
    The state after closing, to make sure the last ACK arrived and old duplicates expire (around 1 to 2 minutes).

21. **What is a SYN flood?**
    A DoS attack sending many SYNs without completing the handshake. Mitigated by SYN cookies and rate limits.

22. **What are half-open connections?**
    Connections where the SYN/ACK was sent but the final ACK never came (SYN_RECEIVED).

### UDP and comparison

23. **What is UDP?**
    A connectionless, unreliable, low-overhead transport protocol with an 8-byte header.

24. **TCP vs UDP?**
    TCP is reliable, ordered, connection-oriented, slower. UDP is unreliable, unordered, connectionless, faster.

25. **When would you choose UDP over TCP?**
    Real-time traffic (voice, video, games), simple query/response (DNS, DHCP) or when the application handles reliability.

26. **Why does DNS use UDP? When does it use TCP?**
    UDP for fast, small queries; TCP for large responses (over the UDP size limit), zone transfers and DNS over TLS.

27. **Does UDP have flow control? Congestion control?**
    No. The application (or a protocol like QUIC) must implement it.

28. **Can UDP be used for broadcast/multicast?**
    Yes. TCP is unicast only.

29. **What are the IP protocol numbers for TCP, UDP, ICMP, OSPF, GRE and ESP?**
    6, 17, 1, 89, 47, 50.

30. **Which transport does BGP use? OSPF?**
    BGP uses TCP 179. OSPF runs directly over IP (protocol 89), with no TCP/UDP.

### MTU/MSS and troubleshooting

31. **What is MTU and MSS? How are they related?**
    MTU is the largest IP packet on a link (1500). MSS is the largest TCP payload: MTU minus the IP and TCP headers (1460).

32. **What is the DF bit and PMTUD?**
    DF forbids fragmentation. PMTUD uses DF and ICMP "fragmentation needed" to find the smallest MTU on the path.

33. **A website opens but large pages hang, while ping works. What's wrong?**
    Likely an MTU/MSS problem (tunnel/VPN) with ICMP blocked, so PMTUD fails. Fix by lowering MTU, clamping the MSS, or allowing ICMP type 3 code 4.

34. **What does "connection refused" vs "connection timed out" tell you?**
    Refused = a RST came back (nothing listening or an explicit reject). Timed out = no reply, so packets were dropped (firewall, routing, host down).

35. **How do you test if a TCP port is open?**
    `telnet host port`, `nc -zv host port`, `Test-NetConnection -Port`, `nmap -p`.

36. **How do you test a UDP port?**
    `nc -zuv`, `nmap -sU` (less reliable, because no handshake), or an application test.

37. **What does the `established` keyword do in an ACL?**
    Matches TCP segments with the ACK or RST bit set (return traffic of existing connections) in a stateless ACL.

38. **A user complains a file transfer is slow on a fast WAN. What do you check?**
    Latency/RTT and the window size (bandwidth-delay product), packet loss/retransmissions, duplex errors, MTU, QoS or shaping, and TCP window scaling.

39. **How does a stateful firewall handle UDP?**
    It creates a flow entry based on the 5-tuple with a timeout and allows the reply while the entry exists.

40. **Explain what happens in PAT in terms of ports.**
    The NAT device rewrites the source IP to its public IP and the source port to a unique port, so many internal hosts can share one address. The translation table maps the unique port back to the internal host.

---

## My notes

Chetan Amminabhavi
