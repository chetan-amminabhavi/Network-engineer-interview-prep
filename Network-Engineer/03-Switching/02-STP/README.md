# Spanning Tree Protocol (STP, PVST+, RSTP, MST)

## Concepts checklist

- [ ] Why loops are dangerous in switched networks
- [ ] What STP does (in simple words)
- [ ] BPDU, Bridge ID, root bridge election
- [ ] Port roles: Root, Designated, Alternate/Blocked
- [ ] Port states and timers
- [ ] STP cost and path selection
- [ ] PVST+, Rapid PVST+ (RSTP), MST
- [ ] PortFast, BPDU Guard, Root Guard, Loop Guard, UDLD, BPDU Filter
- [ ] Load balancing with per-VLAN root bridges
- [ ] Troubleshooting STP problems
- [ ] Labs 1 to 4 completed

---

## In simple words (read this first)

**Problem:** Companies connect switches with **extra cables for backup**. But if a switch has two paths to another switch, a broadcast frame can go around in a **circle forever**. This is a **Layer 2 loop**.

**Real-life picture:** Imagine a city with roundabouts and no traffic rules. Cars (frames) enter and keep circling, more cars come in, the roads fill up, and everything stops. Ethernet frames have **no TTL**, so nothing ever removes them.

**What STP does:** STP is the **traffic police**. It checks the whole network, picks **one boss switch (the Root Bridge)**, and then **blocks the extra links** so only one path exists to every switch. If an active link fails, STP **unblocks** the backup link.

| Idea | Simple meaning |
|---|---|
| **Root Bridge** | The "boss" switch. Everyone calculates their best path to it |
| **BPDU** | The "hello message" switches send each other to share information |
| **Root port** | My **best road toward the boss** (one per non-root switch) |
| **Designated port** | The port that **forwards traffic for a link** (the best one on each link) |
| **Blocked / Alternate port** | A **backup road** that is switched off to prevent a loop |

**One-line summary:** STP = choose a boss, find each switch's best path to the boss, and block everything else so there are no loops.

---

## 1. Why we need STP: the loop problems

Redundant links are good (backup), but without STP they cause:

| Problem | What happens |
|---|---|
| **Broadcast storm** | Broadcasts circle forever and multiply, using all bandwidth and CPU |
| **MAC table instability** | The same MAC address is seen on different ports again and again, so the switch keeps updating the table |
| **Multiple frame copies** | The destination receives duplicate frames |

Symptoms in real life: network very slow or completely down, switch CPU 100%, all link LEDs blinking rapidly, MAC flapping logs (`%SW_MATM-4-MACFLAP_NOTIF`).

---

## 2. How STP works: the 3 steps

STP is defined in **IEEE 802.1D**. It runs automatically, on by default on Cisco switches.

1. **Elect one Root Bridge** (lowest Bridge ID wins)
2. **Elect one Root Port on each non-root switch** (the best path to the root)
3. **Elect one Designated Port on each link** (the best port on that segment). All other ports are **blocked**

### BPDU (Bridge Protocol Data Unit)
- The hello message of STP, sent every **2 seconds** by default (multicast **01:80:C2:00:00:00**)
- Contains: Root Bridge ID, sender's Bridge ID, **path cost** to the root, port ID, timers
- Two types: **Configuration BPDU** (normal hello) and **TCN BPDU** (topology change notification)
- The root bridge creates BPDUs. Other switches **relay** them

### Bridge ID (BID) = Priority + VLAN ID + MAC address
| Part | Size | Notes |
|---|---|---|
| Priority | 4 bits (multiples of **4096**) | Default **32768** |
| Extended System ID (VLAN ID) | 12 bits | Why the default shows as 32769 for VLAN 1 (32768 + 1) |
| MAC address | 48 bits | Tie-breaker |

**Lowest BID wins.** Compare priority first, then MAC address. So the **oldest switch (lowest MAC)** may become the root by accident. Always set the root bridge **manually**.

---

## 3. Step 1: Root Bridge election

- All switches think they are the root at start and send BPDUs
- When a switch receives a BPDU with a **lower BID**, it accepts that switch as root and stops claiming
- Lowest BID wins. Takes seconds

### Make a switch the root
```
spanning-tree vlan 10 root primary      ! sets priority to 24576 (or lower than the current root by 4096)
spanning-tree vlan 10 root secondary    ! sets priority to 28672
spanning-tree vlan 10 priority 4096     ! set exact value (multiples of 4096)
```
Best practice: root = **core/distribution switch** (never an access switch). Set the **secondary root** as a backup.

---

## 4. Step 2: Root Port election (non-root switches)

Each non-root switch picks **one root port**, the port with the best path to the root, using these tie-breakers in order:

1. **Lowest total path cost** to the root
2. **Lowest sender Bridge ID** (the neighbor's BID)
3. **Lowest sender Port ID**
(4. Lowest own port ID, rarely needed)

### STP path cost (default)
| Link speed | Classic (short) cost | Long (RSTP/MST) cost |
|---|---|---|
| 10 Mbps | 100 | 2,000,000 |
| 100 Mbps | 19 | 200,000 |
| 1 Gbps | **4** | 20,000 |
| 10 Gbps | **2** | 2,000 |

Cost is added **as BPDUs go outward** (each switch adds the cost of its receiving port).

Change cost: `spanning-tree vlan 10 cost 10` (on an interface). Change port priority: `spanning-tree vlan 10 port-priority 64` (lower is better, default 128).

---

## 5. Step 3: Designated Port election

- On **every link (segment)** one port is **designated**, and it forwards traffic toward that segment
- All ports on the **root bridge are designated**
- On other links, the port whose switch has the **lowest cost to the root** is designated (tie-breakers: lowest BID, then lowest port ID)
- Ports that are neither root nor designated become **alternate (blocked)**

### Port roles summary
| Role | Meaning | Forwards? |
|---|---|---|
| **Root port** | Best path to the root (non-root switches) | Yes |
| **Designated port** | Best port on a segment | Yes |
| **Alternate / Blocked port** | Backup path to the root | **No** |
| **Backup port** (RSTP) | Backup for a designated port on the same switch (shared medium) | No |
| **Disabled** | Shut down | No |

---

## 6. Port states and timers (classic 802.1D)

| State | Sends BPDUs | Learns MACs | Forwards data | Time |
|---|---|---|---|---|
| **Blocking** | No (listens) | No | No | up to **20 s** (Max Age) |
| **Listening** | Yes | No | No | **15 s** (Forward Delay) |
| **Learning** | Yes | **Yes** | No | **15 s** (Forward Delay) |
| **Forwarding** | Yes | Yes | **Yes** | - |
| **Disabled** | No | No | No | - |

### Timers
| Timer | Default | Meaning |
|---|---|---|
| **Hello** | 2 s | How often the root sends BPDUs |
| **Forward Delay** | 15 s | Time in listening and in learning |
| **Max Age** | 20 s | How long to keep BPDU info before reacting to a lost root path |

**Convergence time in 802.1D:** up to **30 to 50 seconds** (20 s max age + 15 + 15). This is too slow, which is why **RSTP** was created.

---

## 7. STP versions

| Version | Standard | Instances | Convergence | Notes |
|---|---|---|---|---|
| **STP (802.1D)** | IEEE | **One** for all VLANs (CST) | 30 to 50 s | Old, slow |
| **PVST+** | Cisco | **One per VLAN** | 30 to 50 s | Default on Cisco, allows per-VLAN load balancing |
| **RSTP (802.1w)** | IEEE | One for all VLANs | **1 to 2 s** (or less) | Fast, port roles + sync |
| **Rapid PVST+** | Cisco | **One per VLAN** (RSTP) | **Fast** | **Recommended** on Cisco |
| **MSTP (802.1s)** | IEEE | **Several VLANs mapped to few instances** | Fast | Scales for many VLANs, multi-vendor |

### Switch to Rapid PVST+
```
spanning-tree mode rapid-pvst
```

### RSTP improvements (why it is faster)
- Only **3 states:** **Discarding** (blocking + listening + disabled), **Learning**, **Forwarding**
- New roles: **Alternate** (backup to the root port) and **Backup**. These can replace a failed root port **immediately**
- **Edge ports** (PortFast) go straight to forwarding
- **Proposal and agreement** (handshake) between switches on point-to-point links, with no timers needed
- All switches send BPDUs themselves (every 2 s) and detect neighbor loss after **3 missed hellos (6 s)** instead of waiting for Max Age
- Link types: **point-to-point** (full duplex), shared (half duplex), **edge**

### MSTP (Multiple Spanning Tree)
- Groups VLANs into **instances** (for example VLANs 1-50 → instance 1, VLANs 51-100 → instance 2). Fewer STP calculations than PVST+
- Switches must have the same **region name, revision number and VLAN-to-instance mapping**
```
spanning-tree mode mst
spanning-tree mst configuration
 name REGION1
 revision 1
 instance 1 vlan 10,20
 instance 2 vlan 30,40
spanning-tree mst 1 root primary
```

---

## 8. STP protection features (very important)

| Feature | What it does | Where | Command |
|---|---|---|---|
| **PortFast** | Port goes **straight to forwarding** (skips listening/learning). For **end devices only** | Access ports (PC, printer, server) | `spanning-tree portfast` |
| **BPDU Guard** | If a **BPDU arrives** on a PortFast port, the port goes **err-disabled** (protects against rogue switches) | Access ports with PortFast | `spanning-tree bpduguard enable` |
| **BPDU Filter** | **Stops sending/receiving BPDUs** (dangerous, can cause loops) | Rarely used | `spanning-tree bpdufilter enable` |
| **Root Guard** | If a **superior BPDU** (better root) arrives, the port goes **root-inconsistent** (blocked) and recovers automatically when the BPDUs stop | **Designated ports toward access switches/customers** | `spanning-tree guard root` |
| **Loop Guard** | If BPDUs **stop arriving** on a non-designated port, it goes **loop-inconsistent** instead of becoming designated (protects against one-way links) | Root and alternate ports | `spanning-tree guard loop` |
| **UDLD** | Detects **one-way (unidirectional) links** on fiber | Fiber links | `udld enable` / `udld port aggressive` |
| **Uplink/BackboneFast** | Older Cisco speed-ups (not needed with RSTP) | - | - |

### Global shortcuts
```
spanning-tree portfast default            ! PortFast on all access ports
spanning-tree portfast bpduguard default  ! BPDU Guard on all PortFast ports
errdisable recovery cause bpduguard
errdisable recovery interval 300          ! auto-recover after 300 s
```

### Remember
- PortFast = **only for end hosts**. Never on switch-to-switch links
- **BPDU Guard** = "no switches allowed on this port"
- **Root Guard** = "I don't allow another switch to become the root through this port"
- **Loop Guard** = "if my BPDUs vanish, don't start forwarding"

---

## 9. Topology changes (TCN)

- When a port goes to forwarding or from forwarding to blocking, a switch sends a **TCN BPDU** toward the root
- The root informs everyone, and all switches **shorten the MAC table aging time** (from 300 s to 15 s) so stale entries clear fast
- PortFast ports don't cause TCNs (this is a benefit of PortFast)
- Many TCNs (flapping ports) = performance problem. Find the flapping port with `show spanning-tree detail | include ieee|occurr|from|is exec`

---

## 10. Load balancing with PVST+

With one STP per VLAN, you can make a **different switch root for different VLANs**, so both uplinks are used:

- SW1 = root for VLAN 10, secondary for VLAN 20
- SW2 = root for VLAN 20, secondary for VLAN 10

Each access switch then blocks a **different** uplink for each VLAN, so the traffic is shared.

```
! SW1
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root secondary
! SW2
spanning-tree vlan 20 root primary
spanning-tree vlan 10 root secondary
```

---

## Key commands

```
show spanning-tree                          ! all VLANs: root, bridge, ports and roles
show spanning-tree vlan 10
show spanning-tree summary                  ! mode, root per VLAN, features enabled
show spanning-tree root                     ! root bridge ID, cost and root port per VLAN
show spanning-tree bridge
show spanning-tree interface g0/1 detail
show spanning-tree inconsistentports        ! root/loop-inconsistent ports
show spanning-tree blockedports
show spanning-tree detail                   ! topology change counters
show errdisable recovery
show interfaces status err-disabled
show mac address-table                      ! look for MAC flapping
```

### Reading `show spanning-tree vlan 10`
```
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    4106          <- the root's priority (4096 + VLAN 10)
             Address     aabb.cc00.0100
             This bridge is the root   <- appears only on the root
  Bridge ID  Priority    32778 (32768 + 10)
Interface    Role Sts Cost  Prio.Nbr Type
Gi0/1        Root FWD 4     128.1    P2p       <- root port
Gi0/2        Altn BLK 4     128.2    P2p       <- alternate (blocked)
```

### Troubleshooting checklist
1. **Which switch is the root** (`show spanning-tree root`)? Is it the intended core switch? An old access switch with a low MAC may have won
2. **Which ports are blocked, and why?** Is it expected?
3. **Loop in the network?** Look for 100% CPU, MAC flapping, broadcast storms, `show interfaces | include broadcasts`
4. **Err-disabled ports?** (BPDU Guard) `show interfaces status err-disabled`
5. **Root-inconsistent / loop-inconsistent** ports (`show spanning-tree inconsistentports`)
6. **Mixed modes** (PVST+ with RSTP is allowed but slower for the legacy parts)
7. **Native VLAN or trunk mismatch** (STP per-VLAN BPDUs travel on trunks)
8. **Topology change storms** (a flapping port, or PortFast missing on end devices)
9. **Unidirectional links** (fiber) → UDLD
10. **Someone connected a rogue/unmanaged switch**, so enable BPDU Guard
11. **STP disabled on a VLAN** (`no spanning-tree vlan X`), a very dangerous configuration

---

## Labs

All labs work in **Packet Tracer**, **CML** or **EVE-NG**.

### Lab 1: Root bridge election and port roles

**Topology**

<img width="766" height="940" alt="lab1-topology" src="https://github.com/user-attachments/assets/953a92ac-9047-4903-beb6-8c4202d18c34" />


| Link | Ports |
|---|---|
| SW1 – SW2 | Gi0/1 – Gi0/1 |
| SW1 – SW3 | Gi0/2 – Gi0/1 |
| SW2 – SW3 | Gi0/2 – Gi0/2 |

**Steps**
1. Connect the three switches in a triangle with default settings
2. On every switch run `show spanning-tree vlan 1` and note who the root is (the lowest MAC wins by default)
3. Make **SW1** the root: `spanning-tree vlan 1 priority 4096`
4. Check again: SW1 says "This bridge is the root", all SW1 ports are **designated (FWD)**
5. On SW2 and SW3 find the **root port** (toward SW1) and the one **blocked** port on the SW2–SW3 link
6. Predict which end of the SW2–SW3 link blocks: the switch with the **higher BID** blocks (SW3 usually, if its MAC is higher)

**Experiments**
- Shut down SW1 Gi0/1 and watch SW2's blocked/alternate port become forwarding (with `debug spanning-tree events`)
- Change the cost of SW3's Gi0/1: `spanning-tree cost 100` and see the root port move
- Set SW1's priority to 32768 and see the root election change

### Lab 2: PortFast and BPDU Guard

**Topology**

<img width="1568" height="360" alt="lab2-topology" src="https://github.com/user-attachments/assets/7e26c4e7-a83d-47be-be49-35161e612387" />


**Config (access switch)**
```
interface fa0/1
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
interface fa0/2
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
errdisable recovery cause bpduguard
errdisable recovery interval 60
```

**Steps**
1. Connect a PC to Fa0/1 and check that the port comes up in forwarding **immediately** (compare with a port without PortFast: ~30 s wait)
2. Connect another switch to Fa0/2
3. Watch the log: `%SPANTREE-2-BLOCK_BPDUGUARD`, and the port goes **err-disabled**
4. `show interfaces status err-disabled` and `show spanning-tree inconsistentports`
5. Remove the switch, then recover manually (`shutdown` / `no shutdown`) or wait for auto-recovery

**Learn:** PortFast speeds up end devices; BPDU Guard stops users from adding switches.

### Lab 3: Load balancing with per-VLAN root (Rapid PVST+)

**Topology**

<img width="818" height="892" alt="lab3-topology" src="https://github.com/user-attachments/assets/9406b22a-c9a2-4b51-9c12-3ad7b7808564" />


**Config**
```
! All switches
spanning-tree mode rapid-pvst
vlan 10,20
! SW1
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root secondary
! SW2
spanning-tree vlan 20 root primary
spanning-tree vlan 10 root secondary
! SW1, SW2 and SW3: trunks between all switches allowing VLANs 10 and 20
```

**Verify**
- `show spanning-tree root` on SW3: a different **root port** for VLAN 10 and VLAN 20
- `show spanning-tree vlan 10` and `vlan 20` on SW3: one uplink blocked for VLAN 10 and the other uplink blocked for VLAN 20
- Both uplinks are used (each carries one VLAN)

**Experiments**
- Fail SW1 completely and see everything fail over to SW2 in about a second (RSTP)
- Switch to `spanning-tree mode pvst` and compare the time to recover (~30 to 50 s)
- Try MST: put VLAN 10 in instance 1 and VLAN 20 in instance 2

### Lab 4: Root Guard and Loop Guard (protecting the design)

**Topology**

<img width="932" height="892" alt="lab4-topology" src="https://github.com/user-attachments/assets/faba76af-f8bb-4043-bdaa-ea2b444b5abc" />


**Config**
```
! CORE
spanning-tree vlan 1 priority 4096
! DIST
spanning-tree vlan 1 priority 8192
! ACC: protect the port facing the "customer" or a new switch
interface g0/3
 spanning-tree guard root
```
**Steps**
1. Confirm CORE is the root
2. Connect a new switch with priority **0** to ACC Gi0/3 (it would steal the root role)
3. Result: ACC puts Gi0/3 in **root-inconsistent** (`%SPANTREE-2-ROOTGUARD_BLOCK`). CORE stays the root
4. Remove the new switch. The port **recovers by itself**
5. Enable Loop Guard on uplinks: `spanning-tree guard loop`; use UDLD on fiber links

**Learn:** the difference between BPDU Guard (err-disable on access ports) and Root Guard (blocks superior BPDUs and auto-recovers).

**Bonus labs**
- Make STP fail on purpose: add a hub or a cable loop on a switch with `no spanning-tree vlan 1` and watch the broadcast storm
- Check TCN counters with `show spanning-tree detail` after flapping a PortFast and a non-PortFast port
- Configure MST across 3 switches, then break the region name on one switch and see two separate regions

---

## Interview questions

### Basics

1. **What is STP and why is it needed?**
   A protocol that prevents Layer 2 loops by blocking redundant links while keeping them as backups.

2. **What problems do Layer 2 loops cause?**
   Broadcast storms, MAC table instability (flapping) and duplicate frames. Ethernet frames have no TTL, so they circle forever.

3. **Which standard defines STP?**
   IEEE 802.1D (classic), 802.1w (RSTP), 802.1s (MST).

4. **What is a BPDU? How often is it sent?**
   The hello message of STP, carrying root and bridge information. Sent every 2 seconds by the root, relayed by others.

5. **What is the Bridge ID?**
   Priority (4 bits) + VLAN ID/extended system ID (12 bits) + MAC address (48 bits). Lowest wins.

6. **What is the default bridge priority?**
   32768 (shows as 32768 + VLAN ID, so 32769 for VLAN 1). It changes in steps of 4096.

7. **How is the root bridge elected?**
   Lowest bridge ID (priority, then MAC).

8. **Which switch should be the root?**
   A core or distribution switch, set manually. A secondary root should be configured as backup.

9. **How do you set a switch as the root?**
   `spanning-tree vlan X root primary` or `spanning-tree vlan X priority 4096`.

10. **What is `root primary` doing exactly?**
    It sets the priority to 24576, or 4096 lower than the current root's priority if that is lower.

### Port roles and states

11. **What are the STP port roles?**
    Root, designated, alternate/blocked (and backup in RSTP, disabled).

12. **How is the root port chosen?**
    Lowest path cost to the root, then lowest sender BID, then lowest sender port ID.

13. **Which ports on the root bridge are root ports?**
    None. All are designated.

14. **What are the 802.1D port states?**
    Blocking, listening, learning, forwarding, disabled.

15. **How long does 802.1D take to converge?**
    30 to 50 seconds (Max Age 20 + Listening 15 + Learning 15).

16. **What are the default STP costs for 10 Mb, 100 Mb, 1 Gb and 10 Gb?**
    100, 19, 4, 2 (short method).

17. **What is the difference between Max Age, Hello and Forward Delay?**
    Hello 2 s (BPDU interval), Max Age 20 s (how long to keep old BPDU info), Forward Delay 15 s (time in listening and in learning).

18. **Does a blocked port send BPDUs?**
    No, it only listens. It receives BPDUs.

19. **Why is the order "root port, then designated port" important?**
    Each non-root switch first picks its best path to the root. Then each segment gets one designated port. Whatever remains is blocked.

### Versions

20. **STP vs RSTP?**
    RSTP converges in 1 to 2 seconds using proposal/agreement, alternate/backup roles and edge ports. It has 3 states (discarding, learning, forwarding).

21. **What is PVST+ and Rapid PVST+?**
    Cisco's per-VLAN versions of STP and RSTP. Each VLAN has its own spanning tree, which allows load balancing.

22. **What is MST (802.1s)?**
    Maps many VLANs to a few instances, giving fewer STP calculations. Needs the same region name, revision and mapping on all switches.

23. **What is the default STP mode on Cisco switches?**
    PVST+ (on newer platforms Rapid PVST+ is commonly the default or the recommendation).

24. **Is RSTP backward compatible?**
    Yes, but a port connected to an 802.1D switch falls back to classic timers.

25. **What are RSTP edge ports and link types?**
    Edge = PortFast (end devices). Point-to-point = full duplex between switches. Shared = half duplex.

26. **Why can PVST+ be a problem with many VLANs?**
    It runs one STP instance per VLAN, using more CPU and sending more BPDUs. MST solves this.

### Protection features

27. **What is PortFast?**
    Puts an access port directly into forwarding, skipping listening and learning. Only for end devices.

28. **What is BPDU Guard?**
    Err-disables a PortFast port when a BPDU arrives, protecting from rogue switches.

29. **Difference between BPDU Guard and BPDU Filter?**
    Guard shuts the port on receiving a BPDU. Filter silently stops sending/receiving BPDUs (can hide loops).

30. **What is Root Guard?**
    Prevents a port from accepting a superior BPDU (a better root), putting the port in root-inconsistent until the superior BPDUs stop.

31. **What is Loop Guard?**
    Protects against missing BPDUs on non-designated ports (such as one-way links) by placing the port in loop-inconsistent instead of forwarding.

32. **What is UDLD?**
    Detects unidirectional links (fiber) and disables the port.

33. **Where do you use Root Guard vs BPDU Guard?**
    Root Guard on designated ports toward other switches that must never become the root. BPDU Guard on access ports with end devices.

34. **How do you recover an err-disabled port?**
    Fix the cause, then `shutdown` and `no shutdown`, or use `errdisable recovery`.

### Scenarios

35. **The network is very slow and all switch LEDs blink fast. What do you suspect?**
    A Layer 2 loop and broadcast storm. Check `show spanning-tree`, MAC flapping logs, interface counters, and look for a recently added cable or switch. Disconnect the suspected link.

36. **The root bridge is an old access switch. Why?**
    It has the lowest MAC with the default priority. Set the priority manually on the core.

37. **A user plugged a small switch into a wall port and the network went down. How do you prevent it?**
    Enable PortFast and BPDU Guard on all access ports.

38. **How can you use both uplinks of an access switch?**
    Per-VLAN root bridges with PVST+/Rapid PVST+, or MST instances, or EtherChannel.

39. **How would you find which port is causing topology changes?**
    `show spanning-tree detail` and look at the "last change occurred from" interface, then check for a flapping port or missing PortFast.

40. **What is the difference between STP and EtherChannel for redundancy?**
    STP blocks redundant links (only one active). EtherChannel bundles links into one logical link, so STP sees one link and all links forward.

41. **Which side of a link blocks when there is a tie?**
    The port on the switch with the higher BID (or, if on the same switch, higher port ID) is blocked.

42. **Why shouldn't you disable STP?**
    A single mistaken cable can create a loop and take down the whole Layer 2 domain.

---

## My notes

Chetan Amminabhavi
