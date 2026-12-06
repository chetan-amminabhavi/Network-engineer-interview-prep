# Switch Stacking and Layer 2 Security

## Concepts checklist

- [ ] What switch stacking is (StackWise) and why use it
- [ ] Stack master election and stack member roles
- [ ] Stacking vs StackWise Virtual / VSS / vPC (names to know)
- [ ] Port security (MAC limits, violation modes, sticky)
- [ ] DHCP snooping
- [ ] Dynamic ARP Inspection (DAI)
- [ ] IP Source Guard
- [ ] Other L2 protections: storm control, BPDU Guard, unused ports, 802.1X
- [ ] Layer 2 attacks and defenses
- [ ] Labs 1 to 4 completed

---

# Part 1: Switch Stacking

## In simple words (read this first)

**Problem:** An office floor has 4 switches of 48 ports each. Managing 4 separate devices (4 configs, 4 IPs, 4 uplinks, 4 STP participants) is painful.

**Real-life picture:** Four separate small shops versus **one big shop with four sections** and one manager.

**Solution, Stacking:** Connect the switches with special **stack cables** so they behave like **one single switch** with 192 ports. One config, one management IP, one control plane.

| Word | Simple meaning |
|---|---|
| **Stack** | A group of switches working as one logical switch |
| **Stack master (active)** | The "manager" switch that runs the control plane. All config is done here |
| **Stack member** | The other switches (they forward traffic using the master's decisions) |
| **Stack cable / ring** | Special high-speed cables connecting the switches in a **ring** |
| **Stack number** | The ID of each switch (1, 2, 3...). Ports are named by it (Gi**2**/0/5 = switch 2, port 5) |

**One-line summary:** Stacking = many physical switches managed as one logical switch.

---

## 1. Benefits of stacking

| Benefit | Explanation |
|---|---|
| **One management point** | One IP, one config file, one SSH session |
| **Easy growth** | Add a switch to the stack without redesign |
| **Cross-stack EtherChannel** | A port-channel can have links on **different** switches. If one switch dies, the rest keep working (no STP blocking) |
| **Redundancy** | If the master fails, another member becomes master (with minimal outage) |
| **Less STP complexity** | A stack looks like one switch to STP |
| **High-speed stack bandwidth** | StackWise 480 / 1T / 2T (Catalyst 9300 up to 1 Tbps) |

### Limits
- Switches must be of the **same family/compatible** model and the **same software version** (mismatched versions can be auto-upgraded on some platforms)
- Typically limited **distance** (stack cables are short; a rack or adjacent racks)
- The stack is **one failure domain** for software bugs or a bad config (it's one logical device). Reloading the stack affects everyone
- Max members: **8** on Catalyst 3750/3850/9300 (older 3750: 9)

---

## 2. Stack master election

When the stack starts, switches elect a **stack master (active)** using these criteria in order:

1. Switch that is **already the master** (a running stack keeps its master)
2. **Highest stack member priority** (1 to 15, default **1**)
3. Switch with a **saved configuration** (non-default)
4. **Lowest MAC address**

The master stores the **running config**, and members receive it. A **standby** switch is also elected and takes over if the master fails. The others are members.

### Commands
```
switch 1 priority 15            ! make switch 1 the preferred master
switch 2 priority 14            ! preferred standby
switch 3 renumber 2             ! change member number (reload needed)
show switch                     ! members, role, priority, state
show switch detail              ! stack ports and neighbors
show switch stack-ports summary
show switch stack-ring speed
```

### Roles
| Role | Function |
|---|---|
| **Active (master)** | Runs the control plane, config, routing protocols |
| **Standby** | Ready to take over (hot standby, same config sync) |
| **Member** | Forwards traffic with its own hardware |

**Ring design:** members are connected in a **ring**; if one stack cable breaks, traffic flows the other way (half bandwidth). If it **splits into two parts**, a **split stack** can occur (both parts think they are the stack) → IP conflict. Use **StackWise Virtual** or a **dual-active detection** where available.

---

## 3. Related technologies (names asked in interviews)

| Technology | What it is |
|---|---|
| **StackWise (3750/3850/9300)** | Cisco stacking with dedicated stack cables |
| **FlexStack (2960)** | Stacking for 2960-X/XR |
| **StackWise Virtual (Catalyst 9000)** | Two chassis/switches form a virtual switch over normal 10/40/100G links (a stack over **Ethernet**, any distance) |
| **VSS (Catalyst 6500/4500)** | Same idea of a "Virtual Switching System" for two chassis |
| **vPC (Nexus)** | Two Nexus switches keep **separate control planes**, but present one port-channel to the downstream device |
| **MLAG** | Generic term for multi-chassis link aggregation (Arista, Juniper, others) |

**Difference:** stacking/VSS/StackWise Virtual = **one control plane** (one config, one logical switch). vPC/MLAG = **two separate control planes** with coordinated port-channels (each keeps its own config).

---

# Part 2: Layer 2 Security

## In simple words (read this first)

**Problem:** Switches trust devices by default. Anyone can plug a laptop into a wall port and:
- take many IP addresses, or **flood** the MAC table
- run a **rogue DHCP server** and give users a wrong gateway
- send **fake ARP** to steal traffic (man-in-the-middle)
- add their own **switch** and change STP

**Real-life picture:** An office building where **anyone can walk in**. You add: a **guard at each door** (port security), a **reception that issues only valid visitor badges** (DHCP snooping), and a **check that nobody pretends to be someone else** (DAI and IP source guard).

| Feature | Guard analogy | Stops |
|---|---|---|
| **Port security** | Door allows only listed people | Unknown devices, MAC flooding |
| **DHCP snooping** | Only the official reception can issue badges | Rogue DHCP servers, DHCP starvation |
| **DAI** | Checks that the name on the badge matches the person | ARP spoofing, man-in-the-middle |
| **IP Source Guard** | Checks that you use the address you were given | IP/MAC spoofing |
| **BPDU Guard** | No extra switches allowed | Rogue switches, STP attacks |
| **Storm control** | Limits shouting | Broadcast storms |
| **802.1X** | ID check before entering | Unauthorized users/devices |

The order of deployment: **DHCP snooping → DAI → IP source guard** (each uses the **snooping binding table**).

---

## 4. Port security

Limits **which MAC addresses** (and how many) may use a switch port.

### Requirements
- Port must be an **access** (or trunk, with care) port. Not dynamic
```
interface fa0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 switchport port-security aging time 10
```

### MAC address learning options
| Type | Meaning |
|---|---|
| **Static** | You type the allowed MAC (`mac-address aaaa.bbbb.cccc`) |
| **Dynamic** | Learned, **lost on reload** (default) |
| **Sticky** | Learned dynamically **and saved to the running config**; save with `write memory` to keep after a reload |

### Violation modes
| Mode | What happens on a violation | Log/counter | Port state |
|---|---|---|---|
| **Protect** | Drops frames from unknown MACs | **No** log, no counter | Stays up |
| **Restrict** | Drops frames | **Log + counter + SNMP trap** | Stays up |
| **Shutdown** (default) | Port goes **err-disabled** | Log + counter | **Down** until recovery |

A **violation** is when: the max number of MACs is exceeded, or a secure MAC from one port shows up on another secure port.

### Recovery
```
errdisable recovery cause psecure-violation
errdisable recovery interval 300
! or manually:
shutdown
no shutdown
```

### Verify
```
show port-security
show port-security interface fa0/1
show port-security address
show interfaces status err-disabled
show running-config interface fa0/1
```

### Common use
- 1 PC per port: `maximum 1`
- PC + IP phone: `maximum 3` (data + voice MACs)
- Not suitable for ports with a hypervisor or a hub unless the maximum is raised

---

## 5. DHCP snooping

Switch feature that builds a **trust boundary** for DHCP.

### How it works
- Ports are **untrusted** by default (when snooping is enabled)
- **Trusted ports:** uplinks toward the real DHCP server or other switches
- DHCP **server messages** (OFFER, ACK) are **dropped on untrusted ports**, so a rogue DHCP server is blocked
- The switch builds a **binding table**: MAC address, IP address, lease, VLAN, port. DAI and IP source guard use it
- Rate limiting prevents **DHCP starvation** (an attacker requesting all IP addresses)

### Config
```
ip dhcp snooping
ip dhcp snooping vlan 10,20
no ip dhcp snooping information option     ! if upstream is not an option-82-aware relay
interface g0/1                              ! uplink to DHCP server
 ip dhcp snooping trust
interface range fa0/1 - 24
 ip dhcp snooping limit rate 15             ! packets per second, err-disable on exceed
```
Save the binding table so it survives reloads:
```
ip dhcp snooping database flash:snoop.db
```

### Verify
```
show ip dhcp snooping
show ip dhcp snooping binding
show ip dhcp snooping statistics
```

### Option 82
Snooping adds **Option 82** (relay agent info) by default; a DHCP server or relay that doesn't expect it may drop the packet. Fix: `no ip dhcp snooping information option` on the snooping switch (when the switch is not the relay), or enable `ip dhcp relay information trust-all` on the router.

---

## 6. Dynamic ARP Inspection (DAI)

**ARP has no security**: any host can reply "I am 192.168.10.1, my MAC is X" (ARP spoofing / poisoning) and receive other people's traffic (man-in-the-middle).

### How it works
- DAI checks every **ARP request/reply** on **untrusted** ports against the **DHCP snooping binding table** (or static ARP ACLs)
- If the IP-to-MAC pair doesn't match → the ARP packet is **dropped** and logged
- **Trusted ports** (uplinks, router ports) are not inspected

### Config
```
ip arp inspection vlan 10
interface g0/1
 ip arp inspection trust
! Optional extra checks
ip arp inspection validate src-mac dst-mac ip
! Rate limit (default 15 pps, err-disable if exceeded)
interface fa0/1
 ip arp inspection limit rate 20
```
For devices with a **static IP** (no DHCP binding), create an ARP ACL:
```
arp access-list STATIC-HOSTS
 permit ip host 192.168.10.50 mac host aaaa.bbbb.cccc
ip arp inspection filter STATIC-HOSTS vlan 10
```

### Verify
```
show ip arp inspection
show ip arp inspection vlan 10
show ip arp inspection interfaces
show ip arp inspection statistics
```

**Dependency:** DAI needs **DHCP snooping** (for the binding table) or static ACLs. Without bindings, valid hosts get blocked.

---

## 7. IP Source Guard (IPSG)

Stops a host from **using an IP (or MAC) that isn't assigned to it**.

- Filters traffic on an **untrusted access port** using the **DHCP snooping binding table**
- Only packets with the **bound source IP** (and optionally MAC) are allowed
```
interface fa0/1
 ip verify source                 ! check source IP
 ip verify source port-security   ! check source IP and MAC (needs port security)
show ip verify source
```
Static hosts need a manual binding: `ip source binding aaaa.bbbb.cccc vlan 10 192.168.10.50 interface fa0/1`.

---

## 8. Other Layer 2 protections

| Feature | Command / idea | Protects against |
|---|---|---|
| **BPDU Guard / Root Guard** | See the STP notes | Rogue switches, STP manipulation |
| **Storm control** | `storm-control broadcast level 5` and `storm-control action shutdown` | Broadcast/multicast/unicast storms |
| **Disable unused ports** | `shutdown`, put in a "black hole" VLAN | Unauthorized access |
| **Disable DTP** | `switchport mode access` + `switchport nonegotiate` | VLAN hopping (switch spoofing) |
| **Change native VLAN** | Use an unused VLAN | Double-tagging attack |
| **Disable CDP/LLDP on edge ports** | `no cdp enable` | Information leakage |
| **Private VLANs** | Isolated/community ports in one VLAN | Host-to-host attacks inside a VLAN (guest Wi-Fi, hosting) |
| **802.1X (NAC)** | Authenticate with RADIUS (ISE/ClearPass) before the port is enabled | Unauthorized devices/users |
| **MACsec** | Encrypts Layer 2 links | Eavesdropping on the wire |
| **Management security** | SSH only, AAA, ACL on VTY, strong passwords, SNMPv3, NTP, logging | Admin takeover |

### Common Layer 2 attacks
| Attack | What it does | Defense |
|---|---|---|
| **MAC flooding (CAM table overflow)** | Fills the MAC table so the switch floods traffic like a hub, letting the attacker sniff | Port security |
| **ARP spoofing / poisoning** | Fake ARP to become a man-in-the-middle | DAI |
| **DHCP spoofing (rogue server)** | Gives victims a wrong gateway/DNS | DHCP snooping |
| **DHCP starvation** | Uses up the DHCP pool with fake MACs | Port security + snooping rate limit |
| **VLAN hopping** | Switch spoofing or double tagging | Disable DTP, unused native VLAN |
| **STP manipulation** | Becomes root by sending superior BPDUs | BPDU Guard, Root Guard |
| **MAC spoofing** | Copies another host's MAC | Port security (sticky), 802.1X |
| **IP spoofing** | Fake source IP | IP Source Guard, uRPF at L3 |
| **CDP/LLDP reconnaissance** | Learns device/IOS information | Disable on user ports |

---

## Key commands

```
! Stacking
show switch
show switch detail
show switch stack-ports
switch 1 priority 15

! Port security
show port-security
show port-security interface fa0/1
show interfaces status err-disabled
show errdisable recovery

! DHCP snooping / DAI / IPSG
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp inspection vlan 10
show ip arp inspection statistics
show ip verify source
show storm-control
```

### Troubleshooting checklist
**Stack**
1. A member isn't joining: different software version, compatible model?, stack cable, stack port state (`show switch stack-ports`)
2. Wrong master: priority not set, or master election criteria
3. Split stack: restore the cable, use dual-active detection

**Port security**
1. Port is err-disabled: `show port-security interface` (last violating MAC, violation count)
2. Legit new device blocked: wrong max, sticky holds the old MAC (`clear port-security sticky`), phone + PC need max 2 or 3
3. Aging: dynamic MACs age out only if aging is set

**DHCP snooping/DAI**
1. Clients don't get an IP after enabling snooping: the **uplink isn't trusted**, or Option 82 issues, or rate limit exceeded
2. DAI drops legit ARPs: no binding (static host), uplink not trusted, binding table lost after reload (database not saved)
3. Servers with static IPs fail: add static ARP ACL / `ip source binding`

---

## Labs

All labs work in **Packet Tracer**, **CML** or **EVE-NG**. (Stacking cannot be built in most simulators, so Lab 1 is a paper/diagram lab plus command practice; check if your platform supports StackWise.)

### Lab 1: Stacking design and master election (design lab)

**Topology**

<img width="1568" height="350" alt="lab1-topology" src="https://github.com/user-attachments/assets/6c8e841c-f524-451b-b1da-bcf2b1dd5bda" />


**Task (design + commands)**
1. Plan three switches in a ring with stack cables, with switch 1 as master, switch 2 as standby
2. Config to practice (or read on a real/virtual 9300):
```
switch 1 priority 15
switch 2 priority 14
switch 3 priority 1
```
3. Write down what `show switch` should show:
```
Switch#  Role     Mac Address     Priority  State
*1       Active   aabb.cc00.0100  15        Ready
 2       Standby  aabb.cc00.0200  14        Ready
 3       Member   aabb.cc00.0300  1         Ready
```
4. Answer: what happens if the Switch 1 stack cable to Switch 2 breaks? (Ring → traffic flows around the other way.) What if two cables break? (Split stack)
5. Design a **cross-stack EtherChannel** to a core: one link from each switch into an LACP port-channel (`channel-group 1 mode active` on Gi1/0/48, Gi2/0/48, Gi3/0/48)

### Lab 2: Port security

**Topology**

<img width="1322" height="444" alt="lab2-topology" src="https://github.com/user-attachments/assets/03394b41-b24e-4bb7-b0ee-e5de57be7d6b" />


**Config**
```
interface fa0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```
**Steps**
1. Connect PC1 and ping: the MAC becomes a **sticky secure** address (`show port-security address`)
2. Unplug PC1 and connect another PC/laptop (different MAC)
3. See `%PM-4-ERR_DISABLE: psecure-violation` and the port **err-disabled**
4. Recover: `shutdown` / `no shutdown` (or `errdisable recovery`)
5. Change the mode to **restrict** and repeat: the port stays up, drops intruder frames and counts violations
6. Change to **protect**: no log at all, silent drops

**Experiments**
- Set `maximum 2` and test with two PCs behind a small switch
- `clear port-security sticky interface fa0/1` to remove the learned MAC
- Try to generate lots of fake MACs (macof in a Kali lab) to see MAC flooding blocked

### Lab 3: DHCP snooping against a rogue DHCP server

**Topology**

<img width="1568" height="430" alt="lab3-topology" src="https://github.com/user-attachments/assets/77ffcc50-3141-4700-8e60-25ede9b7f81b" />


**Config (SW1)**
```
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
interface g0/1
 ip dhcp snooping trust
interface range fa0/1 - 2
 ip dhcp snooping limit rate 10
```
**Steps**
1. Configure the real DHCP server (on a router or server) on the trusted uplink
2. Without snooping: set up a rogue DHCP server on Fa0/2. A PC may get the wrong gateway
3. Enable snooping: the PC gets an IP only from the real server. `show ip dhcp snooping` counts dropped packets
4. `show ip dhcp snooping binding` shows the PC's MAC, IP, lease, VLAN and port
5. Test starvation: many DHCP requests exceed the rate limit → port err-disabled

### Lab 4: Dynamic ARP Inspection and IP Source Guard

**Topology**

<img width="1568" height="398" alt="lab4-topology" src="https://github.com/user-attachments/assets/7af267e6-b44f-457a-b9aa-d25374b8040d" />


**Config (SW1; builds on Lab 3)**
```
ip arp inspection vlan 10
interface g0/1
 ip arp inspection trust
interface fa0/1
 ip verify source
```
**Steps**
1. PC1 gets its address via DHCP (the binding is created)
2. Attacker sends a forged ARP ("192.168.10.1 is at the attacker's MAC"), for example with `arpspoof`/Ettercap in a lab
3. `show ip arp inspection statistics` shows **dropped ARPs**; the logs show `%SW_DAI-4-DHCP_SNOOPING_DENY`
4. A static-IP host fails ARP: create an **ARP ACL** or **static binding** and apply it
5. Enable IP Source Guard on the access port: change PC1's IP manually, and traffic is dropped (`show ip verify source`)

**Bonus labs**
- Configure **storm control** and generate a broadcast storm
- Configure **802.1X with a RADIUS** (FreeRADIUS) server
- Configure **private VLANs** (isolated and community ports)
- Build the full "secure access port" template: PortFast, BPDU Guard, port security, DHCP snooping, DAI, IPSG, storm control, CDP off

---

## Interview questions

### Stacking

1. **What is switch stacking?**
   Connecting multiple switches with stack cables so they act as one logical switch with a single management and control plane.

2. **Benefits of stacking?**
   One IP/config, easy scaling, cross-stack EtherChannel, redundancy, simple STP, and high-speed stack bandwidth.

3. **How is the stack master elected?**
   Existing master, highest priority (1 to 15), a saved config, then lowest MAC address.

4. **How do you make a specific switch the master?**
   `switch <n> priority 15`, then reload the stack (or the member).

5. **What is a cross-stack EtherChannel?**
   An EtherChannel with member ports on different switches of the stack, so a switch failure doesn't break the bundle.

6. **What happens if the stack master fails?**
   The standby switch takes over as the new master; the stack keeps forwarding with minimal disruption.

7. **What is a split stack?**
   When the ring breaks into two parts and each thinks it is the full stack, which can cause duplicate IPs. Prevented by ring cabling and dual-active detection.

8. **Stacking vs StackWise Virtual / VSS / vPC?**
   Stacking, VSS and StackWise Virtual make one logical switch (one control plane). vPC/MLAG keeps two control planes but shares port-channels.

9. **What are the limits of stacking?**
   Same family, software version compatibility, short distance (for stack cables), single failure domain.

### Port security

10. **What is port security?**
    A switch feature that limits which and how many MAC addresses can use a port.

11. **What are the violation modes?**
    Protect (silent drop), restrict (drop + log/counter), shutdown (err-disable, default).

12. **What is a sticky MAC?**
    A dynamically learned MAC saved into the running config; save with `write memory` to keep it after reload.

13. **What are the default port security settings when enabled?**
    Maximum 1 MAC, violation shutdown, no sticky.

14. **A port is err-disabled by port security. How do you recover?**
    Remove the cause, then `shutdown` / `no shutdown`, or use `errdisable recovery cause psecure-violation`.

15. **Does port security work on a trunk or dynamic port?**
    It must be statically access or trunk; it cannot be on a dynamic (auto/desirable) port.

16. **How do you allow a PC and an IP phone on one port?**
    Set the maximum to 2 or 3 (data MAC plus voice MAC).

17. **What attack does port security stop?**
    MAC flooding (CAM overflow), unauthorized device connection, and some MAC spoofing.

### DHCP snooping, DAI, IPSG

18. **What is DHCP snooping?**
    A feature that blocks DHCP server messages from untrusted ports, protecting from rogue DHCP servers, and builds the binding table.

19. **Which ports should be trusted?**
    Uplinks to the DHCP server, router or other switches. Never user ports.

20. **What does the DHCP snooping binding table contain?**
    MAC, IP, lease time, VLAN, interface.

21. **What is DHCP starvation and how do you stop it?**
    An attacker consumes all addresses with spoofed MACs. Stop it with port security and DHCP snooping rate limits.

22. **What is Option 82 and why can it break DHCP?**
    Relay agent information that snooping adds. A DHCP server/relay that doesn't accept it drops the request. Use `no ip dhcp snooping information option` or trust it.

23. **What is ARP spoofing?**
    A host sends false ARP replies to associate its MAC with another host's IP and intercept traffic.

24. **What is Dynamic ARP Inspection?**
    A feature that validates ARP packets against the DHCP snooping binding table, dropping invalid ones.

25. **What does DAI depend on?**
    DHCP snooping bindings (or static ARP ACLs).

26. **How do you handle hosts with static IPs under DAI?**
    Add an ARP ACL or a static DHCP snooping binding.

27. **What is IP Source Guard?**
    Filters traffic on an access port so only the bound source IP (and MAC) is allowed. Uses the snooping table.

28. **In what order do you deploy DHCP snooping, DAI and IPSG?**
    DHCP snooping first (the base), then DAI, then IP Source Guard.

### General L2 security

29. **List Layer 2 attacks and mitigations.**
    MAC flooding → port security; DHCP spoofing → snooping; ARP spoofing → DAI; VLAN hopping → disable DTP/native VLAN; STP attacks → BPDU/Root Guard; IP spoofing → IPSG.

30. **How do you secure an unused port?**
    Shut it down, assign it to an unused VLAN, set it to access mode, and disable DTP.

31. **What is storm control?**
    Limits the rate of broadcast/multicast/unicast traffic on a port and can shut the port or send a trap.

32. **What is 802.1X?**
    Port-based network access control: the device authenticates (usually with RADIUS) before the port forwards traffic. Roles: supplicant, authenticator (switch), authentication server.

33. **What are private VLANs?**
    A VLAN split into isolated, community and promiscuous ports to stop hosts in the same VLAN from talking to each other.

34. **What is MACsec?**
    IEEE 802.1AE encryption of Ethernet frames between switches or hosts.

35. **How would you secure a new access layer design?**
    PortFast + BPDU Guard, port security or 802.1X, DHCP snooping + DAI + IPSG, storm control, unused ports shut, no DTP, unused native VLAN, management over SSH with AAA.

### Scenarios

36. **After enabling DHCP snooping, no PC gets an IP. Why?**
    The uplink to the DHCP server isn't trusted, or Option 82 is being dropped, or the rate limit is too low.

37. **After enabling DAI, a server with a static IP loses connectivity. Why?**
    There's no DHCP binding for it. Add an ARP ACL or a static binding.

38. **A user plugs in a cheap switch and the network has issues. How do you stop it?**
    BPDU Guard, port security (max 1 or 2), and 802.1X.

39. **Users complain their traffic is slow and a man-in-the-middle is suspected. What do you check?**
    ARP table on a client (gateway MAC), `show ip arp inspection`, MAC flapping logs, then enable DHCP snooping and DAI.

40. **How would you find which port a rogue DHCP server is on?**
    Enable snooping to log the dropped offers (`show ip dhcp snooping statistics`), check the logs for the offending interface, and trace the MAC with `show mac address-table`.

---

## My notes

Chetan Amminabhavi
