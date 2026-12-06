# EtherChannel (LACP, PAgP, Static)

## Concepts checklist

- [ ] What EtherChannel is and why we use it
- [ ] LACP vs PAgP vs static (`on`)
- [ ] Negotiation modes and which combinations work
- [ ] Rules: what must match on all member ports
- [ ] Load balancing methods
- [ ] Layer 2 and Layer 3 EtherChannel
- [ ] Interaction with STP
- [ ] Troubleshooting (suspended and mismatched ports)
- [ ] Labs 1 to 4 completed

---

## In simple words (read this first)

**Problem:** You connect two switches with **two cables** for speed and backup. But STP sees a loop and **blocks one cable**, so you pay for two cables and use only one.

**Real-life picture:** Two single-lane roads between two cities, but the traffic police close one of them to avoid a loop. Wasteful.

**Solution, EtherChannel:** Bundle the two (or more, up to 8) cables into **one logical link**, like turning two single-lane roads into one **wide highway**. STP now sees **one link**, so nothing is blocked, and all cables carry traffic.

| Benefit | Meaning |
|---|---|
| **More bandwidth** | 2 x 1 Gbps links behave like a 2 Gbps link (each conversation still uses one cable) |
| **Redundancy** | If one cable fails, the others keep working (no STP recalculation, almost no downtime) |
| **No STP blocking** | All links forward |
| **Easy management** | Configure the logical interface once (`Port-channel`) |

**One-line summary:** EtherChannel = many physical cables bundled into one logical link, so all of them can be used.

---

## 1. Key terms

| Term | Meaning |
|---|---|
| **EtherChannel** | The technology (Cisco name) |
| **Link Aggregation (LAG)** | The generic/industry name |
| **Port-channel** | The **logical interface** (`interface port-channel 1`) |
| **Channel-group** | The command that puts physical ports into the bundle |
| **Bundle members** | The physical ports in the channel (up to **8 active**; LACP also allows up to 8 standby) |

---

## 2. Three ways to build a channel

| Method | Standard | Negotiates? | Modes |
|---|---|---|---|
| **LACP** (802.3ad / 802.1AX) | **IEEE (open standard)** | Yes | `active`, `passive` |
| **PAgP** | **Cisco proprietary** | Yes | `desirable`, `auto` |
| **Static ("on")** | None | **No** | `on` |

### Which combinations work?

**LACP**
| | Active | Passive |
|---|---|---|
| **Active** | ✅ Channel | ✅ Channel |
| **Passive** | ✅ Channel | ❌ No channel (both are waiting) |

**PAgP**
| | Desirable | Auto |
|---|---|---|
| **Desirable** | ✅ Channel | ✅ Channel |
| **Auto** | ✅ Channel | ❌ No channel |

**Static `on`**
- `on` ↔ `on` works. `on` with LACP/PAgP **never** forms a channel
- No negotiation, so a **misconfiguration can cause a loop** with no warning

**Simple memory trick:** "Active/Desirable ask. Passive/Auto wait. Two waiters never meet."

**Never mix** LACP and PAgP on the two sides. Use **LACP** in new designs (works with other vendors: Juniper, Aruba, Linux servers, firewalls).

---

## 3. Rules: what must match

All member ports (on the same switch) must have the **same**:

- **Speed and duplex**
- **Switchport mode** (all access or all trunk)
- **Access VLAN** (access) or **trunk allowed VLANs and native VLAN** (trunk)
- **STP settings** (cost, PortFast, etc.)

Both **switches** should agree on: **protocol** (LACP/LACP), **mode combination** that works, and the same **trunk/VLAN settings**.

If something is different, the port may become **suspended** (flag `s`) or **not bundle** (`I` stand-alone), which is a common troubleshooting issue.

**Best practice:** configure the **Port-channel interface** (settings applied there are pushed to all members), and set trunk settings on the port-channel.

---

## 4. Configuration

### LACP trunk (the standard design)
```
interface range g0/1 - 2
 channel-group 1 mode active
!
interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
```
Do the same on the other switch (`active` or `passive`).

### PAgP
```
interface range g0/1 - 3
 channel-group 1 mode desirable
```

### Static
```
interface range g0/1 - 2
 channel-group 1 mode on
```

### Layer 3 EtherChannel (routed)
```
interface port-channel 2
 no switchport
 ip address 10.0.0.1 255.255.255.252
interface range g1/0/1 - 2
 no switchport
 channel-group 2 mode active
```
Used between **core switches or to a router/firewall** (no VLANs, just IP).

### Useful LACP options
```
lacp system-priority 100            ! decides which switch controls the bundle (lower wins)
lacp port-priority 100              ! decides which ports are active when more than 8
interface g0/3
 channel-group 1 mode active
 lacp rate fast                     ! LACPDU every 1 s (default is every 30 s)
```
- **`lacp max-bundle 4`** limits active links, the rest stay on **hot standby**
- **Minimum links:** `port-channel min-links 2` brings the whole port-channel down if fewer than 2 links are up (so a router can switch to another path)

---

## 5. Load balancing

Traffic is **not** split packet by packet. The switch creates a **hash** from fields of each frame and uses it to select **one member link**. So a **single conversation always uses one link**, but different conversations spread across links.

### Hash options (global command)
```
port-channel load-balance src-dst-ip
```
| Method | Based on |
|---|---|
| `src-mac` | Source MAC |
| `dst-mac` | Destination MAC |
| `src-dst-mac` | Both MACs |
| `src-ip` / `dst-ip` / `src-dst-ip` | IP addresses (**good default**) |
| `src-port` / `dst-port` / `src-dst-port` | Layer 4 ports (platform dependent) |

**Choose the method that gives the most variety.** Example: many clients talking to **one server** → use **src-ip** (the destination never changes, so `dst-ip` would put all on one link).

**Number of links and hashing:** with 2, 4 or 8 links the load splits evenly. With 3, 5, 6 or 7 links the spread is **uneven** (hash has 8 buckets), which is why 2, 4 or 8 is recommended.

Check: `show etherchannel load-balance` and `test etherchannel load-balance interface po1 ip 10.1.1.1 10.2.2.2`.

---

## 6. EtherChannel and STP

- STP sees the **Port-channel as one link**; it uses the port-channel's cost and BPDUs go out on **one** physical member
- If a member fails, **STP doesn't recalculate** (the channel stays up)
- If the **whole** channel goes down, STP reconverges as usual
- STP cost of a Port-channel is calculated from the **total** bandwidth (you can see it change if links are added)

---

## 7. Related designs (know the names)

| Design | Meaning |
|---|---|
| **Stack / VSS / vPC** | A channel can span **two physical switches** (multi-chassis EtherChannel) so that no link is blocked and a switch failure is tolerated. VSS (Catalyst 6500/9000), vPC (Nexus), StackWise (stack) |
| **Server NIC teaming (LACP bonding)** | A server with 2 NICs forms a channel to the switch |
| **Layer 3 channel** | Between routers/core switches |

---

## Key commands

```
show etherchannel summary          ! the most important command
show etherchannel port-channel
show etherchannel detail
show interfaces port-channel 1
show lacp neighbor
show lacp internal
show pagp neighbor
show etherchannel load-balance
show interfaces trunk
show spanning-tree interface port-channel 1
show running-config interface g0/1
```

### Reading `show etherchannel summary`
```
Group  Port-channel  Protocol    Ports
1      Po1(SU)       LACP        Gi0/1(P)   Gi0/2(P)
```
| Flag | Meaning |
|---|---|
| **S** | Layer 2 channel |
| **R** | Layer 3 channel |
| **U** | In use (the port-channel is up) |
| **D** | Down |
| **P** | Port is **bundled** in the channel ✅ |
| **I** | **Stand-alone** (not bundled) |
| **s** | **Suspended** (a mismatch with the rest of the channel) ❌ |
| **H** | Hot-standby (LACP) |
| **w** | Waiting to be aggregated |

**Good:** `Po1(SU)` with `(P)` members. **Bad:** `(s)`, `(I)`, or `Po1(SD)`.

### Troubleshooting checklist
1. `show etherchannel summary`: are all ports `(P)`?
2. **Mode mismatch:** both sides passive/auto, LACP with PAgP, `on` with a negotiating mode
3. **Different settings on member ports** (speed, duplex, VLAN, trunk allowed list, native VLAN, STP). Look for the `%EC-5-...` log or `suspended` flag
4. **Port-channel number** only has local meaning (it can differ between switches), but the **members must be configured identically** on each side
5. **Different channel-group numbers** used for ports that should be in one bundle
6. **Ports in different VLANs/modes** (one trunk, one access)
7. **STP issue:** the channel is err-disabled (`etherchannel misconfig guard`)
8. **Uneven traffic:** wrong hash method, or few flows
9. **Physical:** fiber/cable, SFP type mismatch, one link flapping
10. **Layer 3 channel:** the IP address is on the Port-channel, **not** on the member ports
11. Tip: **shut down** member ports before changing config, then `no shutdown` (or change settings on the port-channel interface)

### EtherChannel Misconfig Guard
Enabled by default: if a switch sees **BPDUs from the same neighbor on ports in a channel it didn't negotiate** (for example one side `on`, the other not channeled), it **err-disables** the ports to avoid a loop.

---

## Labs

All labs work in **Packet Tracer**, **CML** or **EVE-NG**.

### Lab 1: LACP EtherChannel between two switches

**Topology**

<img width="986" height="236" alt="lab1-topology" src="https://github.com/user-attachments/assets/4c23f744-dd5e-45eb-a717-e660b3282b8f" />


| Link | Ports |
|---|---|
| SW1 – SW2 | Gi0/1 – Gi0/1 and Gi0/2 – Gi0/2 |

**Config (both switches)**
```
interface range g0/1 - 2
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
```
(On switches that support both encapsulations add `switchport trunk encapsulation dot1q` first.)

**Verify**
- `show etherchannel summary` → `Po1(SU)` with `Gi0/1(P)` and `Gi0/2(P)`
- `show spanning-tree`: **only the port-channel** appears, nothing is blocked
- `show lacp neighbor` shows the partner

**Experiments**
- Shut `g0/1` and keep pinging: almost no packet loss (compare with a normal STP failover)
- Change SW2 to `passive`: it still works. Change both to `passive` and see it fail
- Run `show interfaces port-channel 1`, which shows the combined bandwidth

### Lab 2: PAgP and static EtherChannel

**Topology**

<img width="1070" height="256" alt="lab2-topology" src="https://github.com/user-attachments/assets/923e729f-d989-4a6d-afc7-d043a7b6bde9" />


**Steps**
1. Use 3 links between SW1 and SW2. SW1 `desirable`, SW2 `auto` → channel forms
2. Change both to `auto` → no channel
3. Change SW1 to `on` and SW2 to `desirable` → **no channel**, and STP/Misconfig Guard may err-disable ports
4. Change both to `on` → the channel forms with **no negotiation** (check `show etherchannel summary` shows protocol `-`)
5. Try mixing LACP on one side and PAgP on the other and note the error `Command rejected: ... not compatible`

**Learn:** the compatibility table above, and why `on` is risky.

### Lab 3: Load balancing

**Topology**

<img width="1568" height="434" alt="lab3-topology" src="https://github.com/user-attachments/assets/276490aa-39a0-47e1-ad67-77c138377915" />


**Config**
```
! Both switches
interface range g0/1 - 2
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
port-channel load-balance src-dst-ip
```

**Steps**
1. Check the default method: `show etherchannel load-balance`
2. Use `test etherchannel load-balance interface port-channel 1 ip 192.168.10.11 192.168.10.100` (if the platform supports it) to see which member is picked for each flow
3. Change the method to `src-ip` or `src-mac` and compare which link carries which PC
4. Ping the server from multiple PCs and check the interface counters `show interfaces g0/1 | include rate` on both members

**Learn:** per-flow (not per-packet) balancing, and choosing the hash that fits the traffic pattern (many clients to one server → `src-ip`).

### Lab 4: Troubleshooting a broken EtherChannel

**Topology**

<img width="1530" height="264" alt="lab4-topology" src="https://github.com/user-attachments/assets/ae944304-1239-43e1-971b-59c860bb1e2d" />


**Setup (create the faults on purpose)**
1. Make Gi0/2 a **different trunk allowed VLAN list** than Gi0/1
2. Set one port to **half duplex** or different speed
3. Set SW1 `active` and SW2 `passive` on Gi0/1, but SW2 `on` on Gi0/2

**Find and fix**
| Symptom | Command | Fix |
|---|---|---|
| Port flag `(s)` suspended | `show etherchannel summary`, logs | Make the member port settings identical (config on the port-channel) |
| Flag `(I)` stand-alone | `show lacp neighbor` / `show pagp neighbor` | Mode mismatch: set active/passive or desirable/auto correctly |
| Channel down, ports err-disabled | `show interfaces status err-disabled` | Remove the mismatch, then shutdown and no shutdown |
| `Po1(SD)` | `show etherchannel detail` | No members bundled; check the partner |
| One link overloaded | `show etherchannel load-balance` | Change the hash method |

**Bonus labs**
- Build a **Layer 3** EtherChannel between two multilayer switches with `no switchport` and run OSPF over it
- Set `lacp max-bundle 2` with 3 links and see one in standby (H)
- Use `port-channel min-links 2` and watch the channel go down when only one link is left
- Compare failover time of EtherChannel vs STP backup link

---

## Interview questions

### Basics

1. **What is EtherChannel?**
   A technology that bundles multiple physical links into one logical link, increasing bandwidth and giving redundancy.

2. **Why use it?**
   More bandwidth, redundancy, no STP blocking of the member links, and simple management.

3. **What are the different names for it?**
   EtherChannel (Cisco), Link Aggregation / LAG (industry), port-channel, bonding or teaming (servers).

4. **How many links can be bundled?**
   Up to 8 active links (LACP can also have 8 more on standby).

5. **What protocols can form an EtherChannel?**
   LACP (IEEE 802.3ad/802.1AX), PAgP (Cisco) and static (`on`).

6. **What are the LACP modes?**
   Active (initiates) and passive (waits for LACP packets).

7. **What are the PAgP modes?**
   Desirable (initiates) and auto (waits).

8. **Which mode combinations form a channel?**
   Active-active, active-passive, desirable-desirable, desirable-auto, on-on. Passive-passive and auto-auto do not.

9. **Can you mix LACP and PAgP?**
   No. They are incompatible.

10. **When would you use `on`?**
    When the other device doesn't support negotiation. It is risky because it has no negotiation or checks.

11. **LACP vs PAgP?**
    LACP is open standard and works with other vendors; PAgP is Cisco only. LACP is preferred.

### Rules and config

12. **What must match on member ports?**
    Speed, duplex, switchport mode, VLANs (access VLAN or trunk allowed/native), and STP settings.

13. **What does the port-channel interface do?**
    It is the logical interface. Configuration applied there is pushed to the members.

14. **Does the port-channel number need to match on both switches?**
    No, it only has local significance, though matching is recommended for simplicity.

15. **How do you create a Layer 3 EtherChannel?**
    `no switchport` on the port-channel (and members), assign the IP to the port-channel.

16. **What is `min-links`?**
    The minimum number of active links needed to keep the port-channel up.

17. **What is `lacp rate fast`?**
    LACPDUs every 1 second instead of 30 seconds, giving faster failure detection.

18. **How is the active switch determined in LACP?**
    The switch with the lower LACP system priority (then MAC) controls which ports are active.

### Load balancing

19. **Does EtherChannel balance per packet?**
    No. It balances per flow using a hash, so one flow always uses one link.

20. **A 2 x 1 Gbps EtherChannel: can one file transfer reach 2 Gbps?**
    No. A single flow uses one link (1 Gbps). Multiple flows can use both.

21. **How do you change the load-balancing method?**
    `port-channel load-balance <method>` (global), for example `src-dst-ip`.

22. **Many clients talk to one server and one link is overloaded. What do you do?**
    Use `src-ip` (or `src-mac`), because the destination is always the same so a destination-based hash gives no variety.

23. **Why is 2, 4 or 8 links better than 3 links?**
    The hash divides into 8 buckets; with 3, 5, 6, 7 links the distribution is uneven.

### STP and design

24. **How does EtherChannel interact with STP?**
    STP treats the port-channel as one link, so none of the members is blocked. If one member fails, STP doesn't reconverge.

25. **Which is faster at recovery, EtherChannel or STP?**
    EtherChannel. A failed member is removed from the hash within milliseconds, with no STP recalculation.

26. **What is multi-chassis EtherChannel?**
    A channel that connects to two different switches that appear as one (VSS, vPC, StackWise), giving redundancy even if a whole switch fails.

27. **What is EtherChannel Misconfig Guard?**
    A feature that err-disables ports if it detects an inconsistent channel configuration (to prevent loops).

### Troubleshooting

28. **A port shows `(s)` in `show etherchannel summary`. What does it mean?**
    Suspended: the port's settings don't match the channel or the partner. Compare configs and fix.

29. **A port shows `(I)`. What does it mean?**
    Stand-alone: not bundled, often because of a mode mismatch or no response from the partner.

30. **Port-channel is `SD`. Why?**
    Layer 2 channel, down: no member ports are bundled.

31. **Both switches are configured `passive` and nothing happens. Why?**
    Neither side starts negotiation. One side must be active.

32. **After adding a VLAN to the trunk on one side, the channel breaks. Why?**
    Member/port-channel trunk settings differ (allowed VLANs), causing mismatch. Change settings on the port-channel interface on both sides.

33. **How do you replace or change a bundle without downtime?**
    Add the new links and change the configuration in a maintenance window, one member at a time, or configure the port-channel interface and let the changes apply to all members.

34. **Users report slow speed even though the EtherChannel has 4 links. What do you check?**
    Whether the traffic is spread (counters on each member), the load-balance method, the number of flows, and whether links are suspended.

35. **Can you bundle ports of different speeds?**
    No. Mixed speeds/duplex are not allowed in one channel.

36. **Can a server use LACP?**
    Yes, with NIC teaming/bonding (mode 802.3ad on Linux). The switch side must be configured with LACP (active/passive).

37. **Why not use `on` everywhere?**
    No negotiation, so a miswired or mismatched port can cause a Layer 2 loop and no protocol detects it.

---

## My notes

Chetan Amminabhavi
