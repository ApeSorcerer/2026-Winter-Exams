# CT3531 Networks and Data Communications 2: Exam Analysis

*Exam-focused only: what is asked, how often, and the answers to the question variants. The explanations live in [[CT3531 Topic Notes]]; links below point to the matching section.*

**Papers reviewed:** Semester 1 2023-24 (**A**), Semester 1 2024-25 (**B**), Semester 1 2025-26 (**C**), Autumn 2025-26 repeat sitting (**D**).

## 1. Format
- **Answer any 4 of 5 questions, 25 marks each**, 2 hours, so about **30 minutes per question**. (The Databases and Game Dev papers are 3 of 4 / 3 of 5, so this one is more to write.)
- Figures are used in Q2 (office LAN) and Q3 (router network). Answers refer to named devices in them.

## 2. The big finding: the papers are recycled
Each question slot exists in **only two or three versions**, and every paper is a different mix of them. The questions are word-for-word identical across papers apart from small edits (numbers, switch names, router names, one sub-part).

| Slot | Version 1 | Version 2 | Which papers |
|---|---|---|---|
| **Q1a** subnetting | 8 sites, 8,000+ hosts, **16 or 15** other countries | 4 sites, 16,000+ hosts, **3** other countries | V1: A, D · V2: B, C |
| **Q1b** essay (choose 1 of 3) | DNS · GNS3 · IXPs | IPv4 vs IPv6 · DNS · routing between ASes | V1: A, C · V2: B, D |
| **Q2** VLAN network | Q2a asks for VLAN ids and subnets; Q2c asks "add a new VLAN" | Q2a asks about DHCP per VLAN; Q2c asks "disconnect the router" | V1: A, C · V2: B, D |
| **Q3** OSPF | Galway / Athlone / Dublin / Cork figure (A, D), or the same question on a campus figure (C) | ISP network in Co. Galway (Loughrea, Mervue, Tuam, Oranmore) | A, C, D · B |
| **Q4** internet | mtr, PNI / IP transit / DFZ, Route Server, BGP params, IPv6 | traceroute, Internet Exchange, BGP params, IPv6, routing table | V1: A, C · V2: B, D |
| **Q5** Java sockets | TCP server with a **String** query | TCP server with an **Account object** | String: A, C · Account: B, D |

So the 2026-27 paper is very likely another **mix of the same versions**. Learn **both** versions of every slot and you have effectively seen every question.

## 3. Part-by-part frequency (which parts repeat, which swap)

### Q1 (25 marks = 5 + 5 + 3 + 12)
| Part | In all 4 papers? | Notes | Learn |
|---|---|---|---|
| (a)(i) subnet mask, with logic (5) | **Yes** | Only the numbers change | [[CT3531 Topic Notes#1 Subnetting and route summarisation]] |
| (a)(ii) valid host + broadcast addresses of subnets 1 and 2 (5) | **Yes** | | same |
| (a)(iii) supernet / route summary across all countries (3) | **Yes** | | same (§1.3) |
| (b) 300-word essay (12) | **Yes** | **DNS is an option in 4/4 papers.** GNS3 and IXP in 2/4; IPv4 vs IPv6 and AS routing in 2/4 | topic notes §6, §7, §4.3, §5.1, §4.1 |

### Q2 (5 parts × 5 marks)
| Part | Papers | Learn |
|---|---|---|
| Advantages of VLANs (+ suggest VLAN ids and subnets, **or** + purpose of DHCP per VLAN) | 4/4 | [[CT3531 Topic Notes#2 VLANs and layer 2 loops]] §2.1, §2.3 |
| Port configuration for a named switch + purpose of **802.1Q** | **4/4** | §2.2 |
| Add a new VLAN (steps and configuration) | 2/4 (A, C) | §2.4 |
| Impact of disconnecting the router; can PCs in the same VLAN still ping? | 2/4 (B, D) | §2.3 |
| **Port-based vs MAC-based VLAN; which suits hot-desking** | **4/4, identical wording** | §2.5 |
| **Broadcast storm; possible in the topology?; STP and how it works** | **4/4, identical wording** | §2.6 |

### Q3 (5 parts × 5 marks; in B the split is 6 + 4 + 5 + 5 + 5)
| Part | Papers | Learn |
|---|---|---|
| OSPF purpose/operation + **Dijkstra** + **sink tree** from a named router (B instead asks: do routers run Dijkstra **serially or concurrently**?) | 4/4 | [[CT3531 Topic Notes#3 Dynamic routing, RIP vs OSPF]] §3.2, §3.3 |
| **LSA** format and purpose (B instead: how an LSA from Loughrea is **disseminated reliably**) | 4/4 | §3.4 |
| Normal route between two PCs; **what happens when a named link fails**; how the change is **propagated** | 4/4 | §3.5 |
| **RIP vs OSPF; distance vector vs link state** | **4/4** | §3.1 |
| One config/design part that changes: **MikroTik DHCP server commands** (A, D) · **purpose/use of the loopback address** (C) · **suggest IP subnets for a router's interfaces + MikroTik OSPF setup steps** (B) | 1 each | §3.7, §3.6, §1.4 |

### Q4 (25 marks)
| Part | Papers | Learn |
|---|---|---|
| **traceroute / mtr**: purpose, what it shows (4) | 4/4 (mtr in A, C; traceroute in B, D) | [[CT3531 Topic Notes#4 The wider internet, ASes, BGP, IXPs, transit and diagnostics]] §4.4 |
| **Private Network Interconnect, IP Transit provider, Default Free Zone** (6) | A, C | §4.2 |
| **Route Server**: what, function, why necessary (5) | A, C | §4.3 |
| **Internet Exchange**: purpose, function, why necessary (5) | B, D | §4.3 |
| **BGP peering session key parameters** (4) | **4/4** | §4.1 |
| **IPv6 interface identifier + three transition methods** (6) | **4/4** | [[CT3531 Topic Notes#5 IPv6]] §5.2, §5.3 |
| Read a MikroTik **`/ip route print`** table (2+2+2) | B, D | §3.8 (answers in section 5 below) |

### Q5 (25 marks = 5 + 10 + 10)
| Part | Papers | Learn |
|---|---|---|
| **Socket types in `java.net`; recommend one for VoIP and one for file transfer** (5) | **4/4, identical** | [[CT3531 Topic Notes#8 Java socket programming]] §8.1 |
| **TCP server, one thread per client**, then terminate. Client sends a **String** (A, C) / server sends an **Account** object and receives it back (B, D). **Server code only** (10) | 4/4 | §8.2, §8.3 |
| **UDP version** of the same, using `ByteArrayOutputStream` / `ByteArrayInputStream`; **no threads, no reliability needed** (10) | **4/4** | §8.4 |

## 4. Priority and plan

**Learn first: appears in every paper**
1. Subnetting: mask, host/broadcast ranges, supernet (13 marks, formula-based)
2. VLAN port configuration and 802.1Q; port- vs MAC-based VLANs; broadcast storm and STP
3. OSPF + Dijkstra + sink tree; LSAs; link-failure behaviour; RIP vs OSPF
4. traceroute/mtr; BGP peering parameters; IPv6 interface identifier and transition methods
5. DNS (essay option in every paper)
6. Java: socket types; TCP threaded server; UDP server (both the String and Account versions)

**Then, by version:** route server / PNI / transit / DFZ (V1); Internet Exchange and reading a routing table (V2); loopback, MikroTik DHCP and OSPF commands; the remaining essay options (GNS3, IXPs, IPv4 vs IPv6, AS routing).

**Choosing 4 of 5:** all five are predictable. Q2 is the lowest effort (two of five parts are word-for-word identical every year). Q5 is mostly **code you can memorise**. Q1 is a **method** (plus one essay). So Q1, Q2, Q5 and one of Q3 / Q4 is a solid plan, and Q3 is the more demanding of the two (figure-dependent plus configuration commands).

**Time:** 30 minutes per question. Q1: about 10 minutes for the three calculations and 15-17 for the essay. Q5: the two code parts are 10 marks each, so roughly 12 minutes each.

**Figures:** I could only read the text of the papers, **not the diagrams** (Q2 LAN figure, Q3 network figure). Questions like "port configuration for Switch2-Floor3" or "sink tree from the CS-Building router" depend on them. Practise by applying the rules in §2.2 and §3.3 to each past figure yourself. I can look at the figure pages and draft worked answers if you want.

## 5. Answers to the specific past variants

### Q1(a): subnetting variants (check your method against these)
| Paper | Given | Mask | Subnet 1 | Subnet 2 | Supernet for all countries |
|---|---|---|---|---|---|
| **A** 2023-24 | 8 sites, ≥ 8,000 hosts, `10.32.0.0/16`, 16 other countries | **/19** `255.255.224.0` (2^13 − 2 = 8,190 hosts; 3 bits give 8 subnets) | `10.32.0.0/19`: hosts `10.32.0.1`-`10.32.31.254`, bcast `10.32.31.255` | `10.32.32.0/19`: hosts `10.32.32.1`-`10.32.63.254`, bcast `10.32.63.255` | 17 /16s → round to 32 = 2⁵ → **`10.32.0.0/11`** (covers `10.32.0.0`-`10.63.255.255`). A /12 would only cover 16. |
| **B** 2024-25 | 4 sites, ≥ 16,000 hosts, `10.8.0.0/16`, 3 other countries | **/18** `255.255.192.0` (2^14 − 2 = 16,382 hosts; 2 bits give 4 subnets) | `10.8.0.0/18`: hosts `10.8.0.1`-`10.8.63.254`, bcast `10.8.63.255` | `10.8.64.0/18`: hosts `10.8.64.1`-`10.8.127.254`, bcast `10.8.127.255` | 4 /16s = 2² → **`10.8.0.0/14`** (`10.8.0.0`-`10.11.255.255`) |
| **C** 2025-26 S1 | 4 sites, ≥ 16,000 hosts, `10.16.0.0/16`, 3 other countries | **/18** `255.255.192.0` | `10.16.0.0/18`: hosts `10.16.0.1`-`10.16.63.254`, bcast `10.16.63.255` | `10.16.64.0/18`: hosts `10.16.64.1`-`10.16.127.254`, bcast `10.16.127.255` | **`10.16.0.0/14`** (`10.16.0.0`-`10.19.255.255`) |
| **D** Autumn | 8 sites, ≥ 8,000 hosts, `10.16.0.0/16`, 15 other countries | **/19** `255.255.224.0` | `10.16.0.0/19`: hosts `10.16.0.1`-`10.16.31.254`, bcast `10.16.31.255` | `10.16.32.0/19`: hosts `10.16.32.1`-`10.16.63.254`, bcast `10.16.63.255` | 16 /16s = 2⁴ → **`10.16.0.0/12`** (`10.16.0.0`-`10.31.255.255`) |

The "logic" marks: show the host-bit count (why 13 or 14 bits), why the number of subnets is enough, and the mask conversion. Quote the block size (32 or 64 in the third octet).

### Q4(e) (papers B, D): the `/ip route print` table
- **(i) `0.0.0.0/0` via `10.1.1.2`, distance 110, flags `ADo`:** the **default route**, learned **via OSPF** (dynamic, active). It matches every destination with no more specific route, so it sends "everything else" (the internet) to the next hop `10.1.1.2`. Without it, traffic to unknown destinations is dropped.
- **(ii) Local (connected) networks**, flagged **`C`**, with distance **0** and an **interface** instead of a next-hop IP: `10.1.1.0/24` (ether1), `10.10.10.1/32` (loopback), `172.21.1.0/30` (ether2), `192.168.10.0/24` (ether3), `192.168.182.0/24` (ether4). The `o` entries (`10.1.4.0/24`, `10.10.10.2/32`, `10.10.10.4/32`, `192.168.11.0/24`, `192.168.12.0/24`, `192.168.81.0/24`) are **remote**, learned from OSPF.
- **(iii) GATEWAY:** the **next-hop router's IP** (`10.1.1.2` for all OSPF routes, reached out of ether1). The router forwards matching packets to that address. For connected routes it shows the outgoing interface instead. In route selection the **longest matching prefix** wins first, then **lowest distance**, and the gateway fixes the exit interface. The route only works if the gateway is reachable.

### Q5(a) (all papers), one-line answer
Stream (TCP: `Socket` / `ServerSocket`), datagram (UDP: `DatagramSocket` / `DatagramPacket`), and multicast (`MulticastSocket`). **VoIP → datagram/UDP** (low latency; a late packet is useless, so loss is tolerated). **File transfer → stream/TCP** (reliable, ordered, complete).

## 6. Essay hit-list (Q1b, 12 marks, about 300 words)
Every prompt asks for the **description**, **advantages**, **disadvantages**, and either **competitor technologies** (version 1 set) or **possible evolution** (version 2 set). Structure the essay as exactly that: short description paragraph, then advantages, disadvantages, and competitors/evolution.

| Option | Appears | Competitor / evolution angle to include |
|---|---|---|
| **DNS** | **4/4** | hosts files, mDNS, blockchain naming / DNSSEC, DoT/DoH |
| GNS3 | A, C | Packet Tracer, EVE-NG, CML, ns-3, Mininet; emulation vs simulation |
| Internet Exchange Points | A, C | transit, PNI / private peering, remote peering |
| IPv4 vs IPv6 | B, D | NAT, transition methods, dual stack |
| Routing between ASes (BGP) | B, D | static routing/IGPs, RPKI and BGPsec, hijacks |

Full material: [[CT3531 Topic Notes#6 The Domain Name System (DNS)]], [[CT3531 Topic Notes#7 GNS3]], [[CT3531 Topic Notes#4 The wider internet, ASes, BGP, IXPs, transit and diagnostics]], [[CT3531 Topic Notes#5 IPv6]]. **Prepare DNS plus one more**, and you are covered whichever essay set appears. Preparing two or three of the others protects against an unlucky draw.

## 7. Checklist (tick when you can do it from a blank page)
- [ ] All four Q1(a) variants, quickly, with the method written out
- [ ] Port configuration of any switch in a 3-floor / 2-switch-per-floor LAN (access vs trunk, tagged VLANs)
- [ ] 802.1Q: what it adds to a frame and why
- [ ] Port-based vs MAC-based VLAN, and the hot-desk choice
- [ ] Broadcast storm → STP: root election, port roles, blocking
- [ ] Steps to add a VLAN; effect of removing the router; DHCP per VLAN
- [ ] Dijkstra on a small graph and the resulting sink tree
- [ ] LSA header fields and Router LSA body; reliable flooding
- [ ] Link failure walk-through (detect, new LSA, flood, SPF, forwarding)
- [ ] RIP vs OSPF and distance vector vs link state, side by side
- [ ] MikroTik DHCP-server commands and OSPF setup; what a loopback is for
- [ ] traceroute vs mtr; BGP session parameters; PNI / transit / DFZ; Route Server; IXP
- [ ] IPv6 interface identifier (EUI-64 example) and the three transition methods
- [ ] Read a routing table (flags, gateway, distance, default route)
- [ ] Socket types and the VoIP / file-transfer recommendation
- [ ] TCP threaded server code (String version and Account version) from memory
- [ ] UDP server code with `ByteArrayOutputStream` / `ByteArrayInputStream`
- [ ] A 300-word DNS essay in advantages / disadvantages / competitors form
