# CT3531 Networks and Data Communications 2: Topic Notes

*Explanations only. Companion file: [[CT3531 Exam Analysis]].*

**Contents**
1. Subnetting and route summarisation
2. VLANs and layer 2 loops
3. Dynamic routing, RIP vs OSPF
4. The wider internet, ASes, BGP, IXPs, transit and diagnostics
5. IPv6
6. The Domain Name System (DNS)
7. GNS3
8. Java socket programming

---

## 1 Subnetting and route summarisation

### 1.1 Core ideas
- An IPv4 address is **32 bits**. **CIDR** (Classless Inter-Domain Routing) notation `a.b.c.d/n` says the first **n bits are the network part** and the remaining **32 − n bits are the host part**.
- The **subnet mask** is n ones followed by zeros: /16 = `255.255.0.0`, /19 = `255.255.224.0`, /24 = `255.255.255.0`.
- In every subnet, the all-zeros host part is the **network address** and the all-ones host part is the **broadcast address**. Neither can be given to a host. So a subnet with *h* host bits holds **2^h − 2 usable hosts**.
- **Private ranges (RFC 1918)**, not routed on the public internet (NAT, network address translation, lets them reach it): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

| Prefix | Mask | Usable hosts |
|---|---|---|
| /16 | 255.255.0.0 | 65,534 |
| /17 | 255.255.128.0 | 32,766 |
| /18 | 255.255.192.0 | 16,382 |
| /19 | 255.255.224.0 | 8,190 |
| /20 | 255.255.240.0 | 4,094 |
| /21 | 255.255.248.0 | 2,046 |
| /22 | 255.255.252.0 | 1,022 |
| /23 | 255.255.254.0 | 510 |
| /24 | 255.255.255.0 | 254 |
| /30 | 255.255.255.252 | 2 |

### 1.2 Method for "carve a block into equal subnets"
1. **Host bits needed:** smallest *h* with 2^h − 2 ≥ hosts required.
2. **Prefix length** = 32 − h.
3. **Check the number of subnets:** with a parent block of /p, you get 2^(prefix − p) subnets. This must be ≥ the number of sites. (If it isn't, you need a longer prefix, which means fewer hosts each.)
4. **Block size** in the octet where the mask changes = 256 − (mask octet value). For /19 the third octet mask is 224, so the block size is 32 and subnets start at 0, 32, 64, 96...
5. For each subnet: network = start; **first host = network + 1**; **last host = next network − 2**; **broadcast = next network − 1**.

**Worked example.** Split `172.20.0.0/16` into 6 subnets, each with at least 5,000 hosts.
- 2^12 − 2 = 4,094 is too few; 2^13 − 2 = 8,190 is enough, so *h* = 13 and the prefix is **/19** (`255.255.224.0`).
- Subnets available: 2^(19−16) = 8 ≥ 6. ✔
- Block size = 256 − 224 = 32.
- Subnet 1: network `172.20.0.0/19`, hosts `172.20.0.1`-`172.20.31.254`, broadcast `172.20.31.255`.
- Subnet 2: network `172.20.32.0/19`, hosts `172.20.32.1`-`172.20.63.254`, broadcast `172.20.63.255`.

### 1.3 Route summarisation (supernetting)
Combine several contiguous networks into **one shorter-prefix route** so routers need one table entry instead of many.
1. Count the networks and round **up to the next power of two** (*N*). That uses log2(*N*) bits.
2. New prefix = original prefix − log2(*N*).
3. The block must be **aligned**: the first network must be a multiple of the new block size in the changing octet. Otherwise, find a larger aligned block that covers them all.

**Examples**
- Four /24s `192.168.4.0` to `192.168.7.0` → 4 = 2² → /22 → `192.168.4.0/22` (4 is a multiple of the block size 4 ✔).
- Nine contiguous /24s starting at `172.16.16.0` → round up to 16 = 2⁴ → /20 → `172.16.16.0/20` (16 is a multiple of 16 ✔), which covers `172.16.16.0`-`172.16.31.255`.
- Summaries can **over-cover** (include some unused space). That is acceptable as long as nothing else is reachable through a different path inside that range.

### 1.4 Link addressing
Point-to-point router links need only 2 addresses, so use a **/30** (2 usable hosts), or a /31 (RFC 3021). A LAN with hosts typically gets a /24 or larger. Loopback addresses are **/32** (a single host route).

---

## 2 VLANs and layer 2 loops

### 2.1 What a VLAN is and why use one
A **VLAN (virtual local area network)** splits one physical switched network into several **separate logical layer 2 networks**. Each VLAN is its own **broadcast domain** and normally its own **IP subnet**. Hosts in different VLANs cannot talk directly. Traffic must pass through a **router (layer 3)**.

**Advantages**
- **Smaller broadcast domains**, so less broadcast traffic and better performance.
- **Security / isolation:** departments are separated. Traffic between them has to cross a router, where firewall rules can apply.
- **Flexibility:** group users by function, not by physical location. Moves, adds and changes are done in configuration.
- **Cost:** no separate physical switches per department.
- Easier policy and QoS (quality of service) per group.

**Example plan** (any consistent plan is fine): Sales = VLAN 10, `192.168.10.0/24`; Support = VLAN 20, `192.168.20.0/24`; Accounts = VLAN 30, `192.168.30.0/24`. Matching VLAN ID to the third octet makes it easy to remember. Router gateway = `.1` in each subnet.

### 2.2 802.1Q tagging and port types
**IEEE 802.1Q** is the standard for **VLAN tagging** on Ethernet. A switch inserts a **4-byte tag** into the frame header, so one physical link can carry traffic for many VLANs:
- **TPID** (16 bits, `0x8100`): marks the frame as tagged.
- **PCP** (3 bits): priority (802.1p).
- **DEI** (1 bit): drop eligibility.
- **VID** (12 bits): the VLAN ID. Usable values are 1-4094.
- A tagged frame can be up to 1522 bytes instead of 1518.

| Port type | Carries | Used for |
|---|---|---|
| **Access port** | **One VLAN, untagged.** The switch tags frames on entry and strips the tag on exit, so the end device knows nothing about VLANs | PCs, printers, phones |
| **Trunk port** | **Many VLANs, tagged** with 802.1Q (optionally one untagged *native* VLAN) | Switch-to-switch links, and switch-to-router links |

**Working out a port configuration for a given switch in a diagram**
1. Ports connected to **end devices** → **access** ports, set to that device's VLAN (the VLAN ID is the port's PVID, port VLAN ID).
2. Ports connected to **other switches** (uplinks, inter-switch links) → **trunk** ports, with all the needed VLANs allowed and tagged. For a switch in the middle of the tree, trunk to every neighbour that needs the VLANs.
3. The port facing the **router** → **trunk** carrying all VLANs.
4. Make sure every VLAN is **defined on every switch** that carries it.

### 2.3 Inter-VLAN routing and DHCP
- Devices in different VLANs communicate only via a **layer 3 device**. The common design is **"router on a stick"**: one trunk link to the router, with a **VLAN sub-interface per VLAN**. Each sub-interface has an IP address that acts as the **default gateway** for its subnet.
- **DHCP (Dynamic Host Configuration Protocol)** hands out IP address, mask, gateway and DNS server automatically, in four steps: **Discover, Offer, Request, Acknowledge (DORA)**. Discover is a **broadcast**, and broadcasts do **not cross VLAN boundaries**. So each VLAN needs a DHCP server that is reachable within it (for example the router, with a sub-interface on each VLAN), or a **DHCP relay** forwarding to a central server. Each VLAN needs its own address pool matching its subnet and gateway.

**What the router does, versus what the switches do**
- Hosts in the **same VLAN** talk via the **switches only** (layer 2). **Removing the router does not stop them pinging each other** (provided they already have IP addresses).
- Removing the router **breaks**: communication **between VLANs**, **internet access**, and, if the router runs DHCP, **new address assignment and lease renewals** (existing leases keep working until they expire).

### 2.4 Adding a new VLAN (checklist)
1. **Plan:** choose an unused VLAN ID and a new subnet.
2. **Switches:** define the VLAN on every switch that needs it. Add it (tagged) to the **trunk ports** along the path, and set the relevant **access ports** to it.
3. **Router:** create a **VLAN sub-interface** (with that VLAN ID) on the trunk-facing interface and give it the gateway IP.
4. **DHCP:** new address pool and DHCP server (and network entry) for the subnet.
5. **Internet and policy:** make sure NAT and firewall rules cover the new subnet; add isolation rules as needed.
6. **Test:** a host gets an address, pings its gateway, then another VLAN, then the internet.

MikroTik sketch (bridge VLAN filtering):
```
/interface bridge add name=bridge1 vlan-filtering=yes
/interface bridge port add bridge=bridge1 interface=ether2 pvid=10          # access port, VLAN 10
/interface bridge vlan add bridge=bridge1 vlan-ids=10 tagged=bridge1,ether1 untagged=ether2
/interface vlan add name=vlan10 vlan-id=10 interface=bridge1                 # routed sub-interface
/ip address add address=192.168.10.1/24 interface=vlan10
```

### 2.5 Port-based vs MAC-based VLANs
| | **Port-based** | **MAC-address-based** |
|---|---|---|
| VLAN membership decided by | The **physical switch port** a device is plugged into | The **device's MAC address** |
| Pros | Simple, the most common, easy to manage and secure | The device keeps its VLAN **wherever it plugs in** |
| Cons | If a user moves to another port, the port must be reconfigured | Needs a MAC-to-VLAN table maintained for every device. Doesn't scale well. MAC addresses can be spoofed |

For a **hot-desk** office where users plug laptops in anywhere, **MAC-based** (or authentication-based dynamic assignment such as 802.1X) is more suitable, since the VLAN follows the user/device. Note that if the NIC is in a docking station, it is the *dock's* MAC (or a MAC pass-through setting) that the switch sees.

### 2.6 Broadcast storms and the Spanning Tree Protocol
- **Broadcast storm:** switches **flood** broadcast frames out of every port. If the physical topology contains a **loop** (redundant links between switches), frames circulate forever and multiply. Ethernet frames have **no TTL (time to live)** field to stop this. Link bandwidth and switch CPUs saturate and the network becomes unusable. MAC tables also flap.
- A topology with **redundant switch interconnections** (such as two switches per floor with multiple links) can form such loops.
- **Spanning Tree Protocol (STP, IEEE 802.1D)** prevents it by logically **blocking** some links so the active topology is a loop-free tree, while keeping the blocked links as backups.

**How STP works**
1. Switches exchange **BPDUs (Bridge Protocol Data Units)**.
2. **Elect a root bridge**: the lowest **bridge ID** (priority, default 32768, then MAC address as tiebreak).
3. Each non-root switch picks its **root port**: the port with the lowest path cost to the root (cost depends on link speed).
4. On each network segment, one **designated port** forwards (the one closest to the root).
5. All other ports are put into **blocking** state (no forwarding, but still listening to BPDUs).
6. If a link fails, blocked ports transition to forwarding. Classic STP states: blocking → listening → learning → forwarding (about 30-50 s). **RSTP (Rapid STP, 802.1w)** converges in about a second or so. On MikroTik set the bridge `protocol-mode=rstp`.
- Complementary tools: storm control (rate-limit broadcast traffic), loop protection, and keeping the physical design loop-free.

---

## 3 Dynamic routing, RIP vs OSPF

### 3.1 Static vs dynamic routing, and the two families
- **Static routes** are entered by hand. Fine for tiny networks, but they don't adapt to failures and don't scale.
- **Dynamic routing protocols** let routers discover the topology and adapt. They are either:
  - **Distance vector (DV)**: each router tells its **neighbours** its **whole table** ("I can reach X at distance d"). A router knows only distances and next hops, not the map. Algorithm: **Bellman-Ford**. Example: **RIP**.
  - **Link state (LS)**: each router floods a description of its **own links** to **every router in the area**. Each router builds an identical **map (link-state database)** and computes shortest paths itself with **Dijkstra**. Example: **OSPF**.

| | **RIP** (distance vector) | **OSPF** (link state) |
|---|---|---|
| Metric | **Hop count** (max 15; 16 = unreachable). Ignores bandwidth | **Cost**, based on interface bandwidth (configurable) |
| Updates | Entire table every **30 s** to neighbours | **Event-triggered** LSAs flooded when something changes (plus a refresh every 30 min) |
| Convergence | **Slow**; prone to **count-to-infinity** and routing loops (mitigated by split horizon, poison reverse, hold-down) | **Fast**: each router recomputes immediately from the updated map |
| Scalability | Limited by the 15-hop diameter | **Hierarchical areas**, scales to large networks |
| Subnetting | RIPv1 classful (no VLSM); RIPv2 classless | Classless, VLSM and summarisation |
| Overhead | Low CPU/memory, but chatty periodic updates | More CPU/memory (LSDB + SPF), but less steady-state traffic |
| Transport | UDP port 520 | Directly over IP (protocol 89) |

### 3.2 How OSPF works
- OSPF is an **IGP (interior gateway protocol)**: it routes **inside** one organisation. Version 2 is for IPv4.
- **Areas:** the network is divided into areas, all connected to the **backbone area 0** (`0.0.0.0`). A small network can use a single area 0.
- **Router ID:** a 32-bit identifier written like an IPv4 address, often set to the router's **loopback address**.
- **Neighbour discovery:** routers send **Hello** packets (multicast `224.0.0.5`) every 10 s. A neighbour not heard for the **dead interval** (40 s) is declared down.
- **Adjacency states** (Down → Init → 2-Way → ExStart → Exchange → Loading → **Full**): neighbours swap database summaries (**DBD**), request missing pieces (**LSR**), and receive them (**LSU** carrying LSAs, acknowledged with **LSAck**). On multi-access LANs a **DR (Designated Router)** and **BDR (Backup DR)** are elected to reduce adjacency count.
- **Five packet types:** Hello, Database Description, Link State Request, Link State Update, Link State Acknowledgement.
- Once all routers in an area hold the **same LSDB (link-state database)**, each runs **SPF (Shortest Path First, Dijkstra)** to build its routing table.

**Cost:** lower is better; path cost = sum of link costs. Cisco derives cost from bandwidth (reference bandwidth ÷ interface bandwidth). On MikroTik the default per-interface cost is 10 unless set manually.

### 3.3 Dijkstra's algorithm and the sink tree
**Idea:** start from the source router and repeatedly *settle* the unsettled node with the smallest known distance, then relax (improve) the distances to its neighbours.

**Worked example.** Links (cost): A-B 4, A-C 2, B-C 1, B-D 5, C-D 8, C-E 10, D-E 2, D-F 4, E-F 3. Source = **A**.

| Step | Settle | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 0 | A (0) | 4 (A) | 2 (A) | ∞ | ∞ | ∞ |
| 1 | C (2) | **3 (C)** | | 10 (C) | 12 (C) | ∞ |
| 2 | B (3) | | | **8 (B)** | 12 | ∞ |
| 3 | D (8) | | | | **10 (D)** | 12 (D) |
| 4 | E (10) | | | | | 12 (13 via E is worse) |
| 5 | F (12) | | | | | |

**Shortest-path tree (sink tree) rooted at A:** A → C → B → D, then D has two children: E and F. Total costs: C 2, B 3, D 8, E 10, F 12.

- The tree shows **the route every destination takes from the root**. The **forwarding table** is read off it: the **first hop** of each path (here C is the next hop for everything).
- A "sink tree" is the set of optimal paths to (or from) one node. With symmetric link costs, the tree OSPF computes from a router is the sink tree for that router.
- **Each router runs Dijkstra independently on its own copy of the same database.** There is no need for coordination or ordering, so the routers compute **concurrently, not in sequence**. Each router's tree is rooted at itself, so every router's tree is different.

### 3.4 Link State Advertisements (LSAs)
An **LSA (link-state advertisement)** is the unit of information in the LSDB. A router describes its own links and neighbours in an LSA and **floods** it to all routers in the area.

**Common header (20 bytes):** LS age (seconds since originated; max 3600 s) · Options · **LS type** · **Link State ID** · **Advertising Router** (router ID of the originator) · **LS sequence number** (higher = newer) · **LS checksum** · Length.

**Router LSA body (type 1):** flags · number of links · then for each link: **Link ID**, **Link Data**, **Type** (point-to-point, transit, stub, virtual) and **metric** (cost).

**Common LSA types**
| Type | Name | Originated by / purpose |
|---|---|---|
| 1 | Router LSA | Every router: its links and their costs within the area |
| 2 | Network LSA | The DR: lists routers on a multi-access network |
| 3 | Summary LSA | An area border router: networks reachable in another area |
| 4 | ASBR summary | How to reach an autonomous-system boundary router |
| 5 | AS-external LSA | Routes redistributed from outside OSPF (e.g. a default route) |

**Reliable flooding.** An LSA is sent in an **LSU** to neighbours, which **acknowledge** it (LSAck). Unacknowledged LSAs are **retransmitted** until acknowledged. Each receiving router installs it if it is **newer** (sequence number), then forwards it out its other interfaces. Sequence numbers, ages and checksums prevent stale or corrupt data and endless re-flooding. LSAs are sent on multicast (`224.0.0.5`, or `224.0.0.6` to the DR).

### 3.5 What happens when a link fails
1. Both routers on the link **detect the failure**: immediately if the interface goes down, or when the **dead interval** expires without Hellos.
2. Each originates a **new Router LSA** (higher sequence number) **without** that link.
3. The LSA is **flooded reliably** through the area. Each router updates its LSDB.
4. Every router **re-runs SPF** (after a short delay timer), producing a new tree.
5. Routing/forwarding tables update, and traffic flows on the **next-best path**. Only the changed information is sent, and convergence is typically in seconds or less. A RIP network would have to wait for periodic updates and may count to infinity.

### 3.6 Loopback addresses
A **loopback interface** is a virtual interface that is **always up** (unlike a physical port). It carries a **/32** address and is used for:
- the **OSPF router ID** (stable even if links change);
- a **management address** that is reachable through any working link;
- a stable source/endpoint for **BGP** sessions and tunnels.
It is advertised into OSPF like any other network, so every router can reach it.

### 3.7 MikroTik RouterOS configuration
**Loopback** (a bridge with no ports behaves as an always-up interface):
```
/interface bridge add name=loopback
/ip address add address=10.10.10.1/32 interface=loopback
```
**OSPF**, RouterOS v7:
```
/routing ospf instance add name=ospf1 version=2 router-id=10.10.10.1
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf1
/routing ospf interface-template add area=backbone networks=10.1.1.0/24
/routing ospf interface-template add area=backbone networks=10.10.10.1/32 passive
```
RouterOS v6 equivalent:
```
/routing ospf instance set [find default=yes] router-id=10.10.10.1
/routing ospf network add network=10.1.1.0/24 area=backbone
```
Use the syntax of the RouterOS version in your lab. Check with `/routing ospf neighbor print` and `/ip route print`.

**DHCP server** on a LAN interface:
```
/ip address add address=192.168.10.1/24 interface=ether3
/ip pool add name=pool-lan ranges=192.168.10.100-192.168.10.200
/ip dhcp-server add name=dhcp-lan interface=ether3 address-pool=pool-lan lease-time=1d disabled=no
/ip dhcp-server network add address=192.168.10.0/24 gateway=192.168.10.1 dns-server=192.168.10.1
```
(`/ip dhcp-server setup` runs a wizard that does the same.) **Internet access** needs a default route and source NAT:
```
/ip route add dst-address=0.0.0.0/0 gateway=<ISP-gateway>
/ip firewall nat add chain=srcnat out-interface=ether1 action=masquerade
```

### 3.8 Reading a routing table
`/ip route print` columns and flags:
- **DST-ADDRESS:** the destination prefix. **GATEWAY:** the **next hop**, the IP address of the neighbouring router to send matching packets to. For connected networks it shows the **outgoing interface** instead. **PREF-SRC:** the source address the router uses for packets sent by itself. **DISTANCE:** the **administrative distance**, which says how much a route source is trusted. Lower wins between different protocols.
- **Flags:** **A** active, **D** dynamic, **C** connected, **S** static, **o** OSPF, **b** BGP, **r** RIP.
- Typical distances: connected 0, static 1, eBGP 20, **OSPF 110**, RIP 120, iBGP 200.
- **Connected (C) routes** are the router's **local** networks: the gateway column shows an interface (ether1, loopback) and the distance is 0.
- **Route selection:** (1) **longest prefix match** wins; (2) among equal prefixes, the **lowest administrative distance**; (3) then the lowest metric/cost.
- **`0.0.0.0/0` is the default route.** It matches any destination not covered by a more specific route (it has the shortest possible prefix, so it is chosen last). It is how traffic is sent to "the rest of the internet" without holding every route. Without it, packets to unknown destinations are dropped.

---

## 4 The wider internet, ASes, BGP, IXPs, transit and diagnostics

### 4.1 Autonomous systems and BGP
- An **Autonomous System (AS)** is a network (or group) under one administrative control with a **common routing policy**, identified by an **AS number (ASN)**. Inside an AS, an **IGP** (OSPF) is used. **Between** ASes the internet uses **BGP (Border Gateway Protocol, version 4)**.
- BGP is a **path-vector** protocol. Each route carries the **AS_PATH**, the list of ASes it has traversed. This provides **loop prevention** (reject a route that already contains your own ASN) and a rough distance measure.
- BGP is driven by **policy** (business relationships, cost, preference), not by shortest path. It runs over **TCP port 179**, and sessions go through states Idle → Connect/Active → OpenSent → OpenConfirm → **Established**. Messages: **OPEN, UPDATE, KEEPALIVE, NOTIFICATION**.
- **eBGP** is between different ASes. **iBGP** is between routers in the same AS.
- **Key attributes** in best-path selection: **LOCAL_PREF** (preference inside an AS, highest wins), **AS_PATH length** (shorter wins), origin, **MED** (hint from a neighbour AS), eBGP over iBGP, lowest IGP cost to the next hop. **Communities** tag routes to signal policy.
- **Business relationships:** **customer → provider** (customer pays for transit) and **peer ↔ peer** (usually settlement-free exchange of each other's customer routes). Common policy: announce customer routes to everyone, but announce peer/provider routes only to customers. This avoids becoming free transit between two providers.

**Parameters needed to configure a BGP peering session**
- **Local AS number** and the **neighbour's (remote) AS number** (same ASN = iBGP, different = eBGP).
- **Neighbour IP address**, and the local address/interface the session is sourced from. A **router ID**.
- **Prefixes to advertise** (networks that you originate) and **inbound/outbound filters** or policy.
- **Authentication**: for example an MD5/TCP-AO password.
- **Timers:** keepalive and hold time. Address family (IPv4/IPv6). Multihop/TTL settings if not directly connected.

**Weaknesses and evolution:** BGP trusts what neighbours say, so mistakes or malice cause **route leaks and hijacks** (a famous 2008 case took a video site offline globally). Fixes: **prefix filtering**, **RPKI** (Resource Public Key Infrastructure: cryptographic ROAs state which AS may originate a prefix, enabling route origin validation), **BGPsec**, and the MANRS good-practice initiative. Other issues: global routing-table growth and slower convergence than IGPs.

### 4.2 The Default-Free Zone, transit and peering
- **Default-Free Zone (DFZ):** the set of internet core routers that hold the **full global routing table** (on the order of a million IPv4 prefixes and growing) and have **no default route**. They know where every prefix is. Large "Tier 1" networks sit here.
- **IP transit provider:** a network that **sells access to the entire internet** to a customer. It announces the customer's prefixes to the world and gives the customer routes to everything else. The customer pays (typically on bandwidth, e.g. 95th percentile).
- **Peering:** two networks exchange traffic **between themselves and their customers**, usually **settlement-free**. This reduces transit cost and latency.
- **Private Network Interconnect (PNI):** a **dedicated direct physical link** (cross-connect) between two networks, usually in the same data centre, rather than going through a shared switch. Used for **high-volume** traffic: predictable capacity and performance, but it costs more per link and is point-to-point.

### 4.3 Internet exchange points (IXPs)
- An **IXP** is a **physical location with a shared layer 2 switching fabric** where many networks connect and **peer** with each other, exchanging traffic directly instead of via paid transit. Examples: INEX (Ireland), LINX, AMS-IX, DE-CIX.
- **Why they exist / benefits:** keep **local traffic local** (shorter, faster paths, lower latency), **cut transit costs**, improve resilience and bandwidth, and encourage local content hosting.
- **Participants** need their own ASN, a port, and a BGP session to each peer (or to the route server).
- **Costs/limits:** port and membership fees, a requirement to be physically present (or buy remote peering), and an IXP's own risks: a shared fabric can have outages, and a poorly secured participant can leak routes.
- **Route server:** peering with N participants by hand needs **N(N−1)/2 bilateral BGP sessions** (a full mesh). A **route server** is a BGP server at the IXP: each participant opens **one session to it**, sends its routes, and receives everyone else's routes. It is **transparent**: it does **not** add its own ASN to the AS_PATH, and it does **not forward traffic**. Data still flows directly between participants across the switch. It reduces configuration and is especially valuable to small networks. Policy is controlled with BGP communities. Participants can still run bilateral sessions as well.

### 4.4 Diagnostic tools
- **traceroute** shows the **path** packets take to a destination. It sends probes with **TTL (time to live) = 1, 2, 3...**. Each router decrements the TTL, and the one that hits **0 drops the packet and returns an ICMP "Time Exceeded"**, revealing its address. The destination replies differently (ICMP echo reply or port unreachable). Output: one line per hop with the router IP/name and **round-trip times** (usually three probes). `* * *` means no reply (filtered or rate-limited).
- **mtr** ("my traceroute") **combines traceroute and ping**, running continuously. It shows, per hop: **packet loss %**, packets sent, and **last / average / best / worst RTT** with standard deviation. This helps find **where** loss or latency starts.
- **Interpreting:** loss that begins at a hop and **continues to the destination** is a real problem. Loss only at one intermediate hop is often just that router de-prioritising ICMP. Paths in each direction may differ (**asymmetric routing**).

---

## 5 IPv6

### 5.1 IPv4 vs IPv6
| | **IPv4** | **IPv6** |
|---|---|---|
| Address size | 32 bits (about 4.3 billion) | **128 bits** |
| Notation | dotted decimal `192.0.2.1` | hex groups `2001:db8::1` (`::` replaces one run of zero groups; leading zeros dropped) |
| Header | Variable (20-60 bytes), has a checksum and options | **Fixed 40 bytes**, no checksum; optional features move into **extension headers**, so routers process faster |
| Fragmentation | Routers can fragment | **Only the source** fragments (uses Path MTU Discovery) |
| Address assignment | DHCP or manual | **SLAAC** (stateless autoconfiguration), DHCPv6, or manual |
| Broadcast | Yes | **None**: replaced by **multicast** (and anycast) |
| Address resolution | ARP | **NDP** (Neighbor Discovery Protocol, part of ICMPv6) |
| NAT | Widely used to cope with shortage | Not needed (restores end-to-end addressing) |
| Security | IPsec optional | IPsec was designed in (now optional but supported) |
| Subnets | variable (VLSM) | standard LAN subnet is a **/64** |

**Why move:** IPv4 free address space ran out (the central pool in 2011, regional registries after), pushing **NAT**, which complicates end-to-end communication. IPv6 provides practically unlimited addresses, simpler headers, built-in autoconfiguration and better multicast. **Obstacles:** needs upgrades and staff training, nothing forces change while IPv4 + NAT works, and the two protocols are **not directly compatible**. Adoption has been gradual, and a large and growing share of traffic to major services now uses IPv6.

**Address types:** **global unicast** `2000::/3`; **link-local** `fe80::/10` (automatic, one link only); **unique local** `fc00::/7` (private-like); **multicast** `ff00::/8`; loopback `::1`.

### 5.2 Interface identifier
An IPv6 unicast address is typically **64 bits of network prefix + 64 bits of interface identifier (IID)**. The **IID identifies the interface within its subnet**. How it is determined:
1. **EUI-64** from the MAC address: split the 48-bit MAC in the middle, insert `FF:FE`, and **flip the 7th bit** (the universal/local bit) of the first byte. Example: MAC `00:1A:2B:3C:4D:5E` → `02:1A:2B:FF:FE:3C:4D:5E` → IID `021A:2BFF:FE3C:4D5E`.
2. **Randomly generated** (privacy extensions, RFC 4941) or a **stable opaque** value (RFC 7217), to avoid exposing the MAC and allow tracking. Used by most modern operating systems.
3. **Manually** configured, or assigned by **DHCPv6**.

### 5.3 Transition mechanisms
1. **Dual stack:** hosts and routers run **both IPv4 and IPv6** at once, and use whichever the destination supports. The simplest and most common method, but it needs both address spaces and doubles management.
2. **Tunnelling:** carry IPv6 packets **encapsulated inside IPv4** across an IPv4-only part of the network (examples: 6in4, 6to4, Teredo, 6rd). Lets islands of IPv6 connect, but adds overhead and complexity.
3. **Translation:** convert between IPv4 and IPv6 at a gateway, so an IPv6-only host can reach an IPv4-only server (**NAT64 with DNS64**). Works without dual stack, but is not fully transparent (breaks some end-to-end protocols).

---

## 6 The Domain Name System (DNS)

- **Purpose:** translate human-friendly **names** (`www.example.com`) to **IP addresses** (and back), because people remember names and routers use addresses. A **distributed, hierarchical database** replaced the original single `HOSTS.TXT` file that every host had to download.
- **Hierarchy:** the **root** (`.`) → **top-level domains** (`.com`, `.ie`) → **second-level** (`example.com`) → hosts. Each zone is run by an **authoritative name server**. Authority is **delegated** down the tree.
- **Resolution:** a client asks its **recursive resolver** (at the ISP or a public one). If the answer isn't cached, the resolver walks the tree **iteratively**: root server → TLD server → authoritative server, then returns the answer and **caches** it for the record's **TTL**. Caching makes DNS fast and reduces load.
- **Transport:** mostly **UDP port 53**; **TCP** for large replies and **zone transfers**.
- **Common record types:** **A** (name → IPv4), **AAAA** (name → IPv6), **CNAME** (alias), **MX** (mail server), **NS** (name servers for a zone), **PTR** (reverse lookup, IP → name), **TXT** (arbitrary text, e.g. SPF), **SOA** (zone info).

**Advantages:** human-friendly naming; decentralised administration and scalability; caching for performance; **redundancy** (multiple servers per zone); a name can change IP without users noticing; supports load balancing (multiple records, geo-DNS) and email routing.

**Disadvantages and risks:** **cache poisoning / spoofing** (the original protocol is unauthenticated); **DDoS** attacks on DNS infrastructure; **privacy** (queries are visible in plaintext to the resolver and the network); the root and TLD operators are a point of **central control**; caching delays propagation of changes; added **latency** on a lookup.

**Evolution and alternatives:** **DNSSEC** (digitally signed records, for authenticity), **DNS over TLS / DNS over HTTPS** (encrypted queries). Older/alternative approaches: local `hosts` files, NIS, **mDNS** (local networks), and blockchain-based naming (e.g. ENS, Namecoin), though none replaced the global DNS.

---

## 7 GNS3

- **GNS3 (Graphical Network Simulator-3)** is an open-source tool for designing, building and testing virtual networks. Strictly it is an **emulator**: it runs the **real operating system images** of routers/switches (via **Dynamips**, **QEMU/KVM**, **VirtualBox/VMware**, **Docker**), not a model of their behaviour. A MikroTik **CHR (Cloud Hosted Router)** image runs in it as a real RouterOS router.
- **How it works:** a **drag-and-drop GUI** topology (nodes and links), a **GNS3 server** (local or remote VM) running the devices, consoles into each device, and **Wireshark** capture on any link. A "Cloud/NAT" node connects the virtual lab to the **real network or internet**.
- **Advantages:** no hardware cost; realistic behaviour (the real OS, commands and protocols); safe place to try failures and configurations; useful for **teaching, certification practice, and pre-testing changes**; supports multi-vendor devices and packet capture; free and open source.
- **Disadvantages:** **resource-hungry** (CPU/RAM scale with the number of nodes), vendor images may need **separate licences** (e.g. Cisco IOS), setup has a learning curve, it can't reproduce real hardware **performance/timing**, and large topologies get heavy.
- **Competitors/alternatives:** **Cisco Packet Tracer** (a simulator with a limited command set; easy but not real OS), **EVE-NG**, **Cisco Modeling Labs (CML)**, **Containerlab**, research simulators like **ns-3** and **OMNeT++**, **Mininet** (SDN/software-defined networking), or a physical lab.
- **Emulation vs simulation:** an *emulator* runs the real code on virtual hardware (accurate, heavy). A *simulator* models behaviour mathematically (lighter, scalable, less realistic).

---

## 8 Java socket programming

### 8.1 Socket types in `java.net`
| Type | Classes | Properties |
|---|---|---|
| **Stream sockets (TCP)** | `ServerSocket` (listens, `accept()`), `Socket` (a connection) | **Connection-oriented, reliable, ordered byte stream**; retransmission, flow and congestion control; more overhead |
| **Datagram sockets (UDP)** | `DatagramSocket`, `DatagramPacket` | **Connectionless, unreliable, unordered** messages; low overhead and latency; may be lost or duplicated; a packet is limited to about 64 KB |
| Multicast | `MulticastSocket` (extends `DatagramSocket`) | UDP to a group of receivers |

(Higher-performance non-blocking versions exist in `java.nio`: `SocketChannel`, `DatagramChannel`.)

**Which to use:** **real-time voice/video (VoIP)** → **datagram (UDP)**: a late packet is useless, so waiting for retransmission hurts; the application tolerates small losses and cares about **low latency/jitter**. **File transfer** → **stream (TCP)**: every byte must arrive **intact and in order**, and TCP provides that.

### 8.2 TCP server: one thread per client (request/response with a String)
```java
import java.io.*;
import java.net.*;

public class QueryServer {
    public static void main(String[] args) throws IOException {
        try (ServerSocket server = new ServerSocket(5000)) {
            while (true) {
                Socket client = server.accept();              // blocks until a client connects
                new Thread(new ClientHandler(client)).start(); // all interaction happens in this thread
            }
        }
    }
}

class ClientHandler implements Runnable {
    private final Socket socket;
    ClientHandler(Socket socket) { this.socket = socket; }

    @Override public void run() {
        try (Socket s = socket;
             ObjectOutputStream out = new ObjectOutputStream(s.getOutputStream());  // create OUT first...
             ObjectInputStream in  = new ObjectInputStream(s.getInputStream())) {   // ...then IN
            out.flush();                                       // sends the stream header
            String query = (String) in.readObject();           // read the client's String
            out.writeObject("Reply to: " + query);             // send the response
            out.flush();
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }                                                      // try-with-resources closes the connection
    }
}
```
**Points to understand**
- `accept()` returns a **new `Socket` per client**. Handing it to a new `Thread` lets the server keep accepting while each client is handled concurrently. (A thread pool via `ExecutorService` is the scalable version.)
- With object streams, **create the `ObjectOutputStream` first and flush** before creating the `ObjectInputStream`; both ends are waiting to read a stream header, and creating input streams first on both sides **deadlocks**.
- Anything sent with `writeObject` must be **`Serializable`**, and both ends need the same class.

### 8.3 TCP server exchanging an object (read, modify, return)
```java
import java.io.Serializable;

class Account implements Serializable {
    private static final long serialVersionUID = 1L;
    private final String id;
    private double balance;
    Account(String id, double balance) { this.id = id; this.balance = balance; }
    void deposit(double amt)  { balance += amt; }
    double getBalance()       { return balance; }
    String getId()            { return id; }
}
```
Only the handler's `run()` body changes:
```java
Account account = new Account("12345", 100.0);        // in a real server: look up from a shared store
out.writeObject(account);                              // send the object to the client
out.flush();
Account updated = (Account) in.readObject();           // client sends back its modified copy
// store 'updated' (synchronise access if the store is shared by threads)
```
Remember: serialising copies the object, so the client edits **its own copy**. If you resend the *same* object instance after changing it, call `out.reset()` (or `writeUnshared`), otherwise the stream may send a back-reference to the earlier, stale version.

### 8.4 UDP server (single-threaded, request/response)
`DatagramSocket` has no connections, so the server learns each client's address from the **packet it receives** and replies to that address and port.
```java
import java.io.*;
import java.net.*;

public class UdpQueryServer {
    public static void main(String[] args) throws Exception {
        try (DatagramSocket socket = new DatagramSocket(5000)) {
            byte[] buffer = new byte[4096];
            while (true) {
                DatagramPacket request = new DatagramPacket(buffer, buffer.length);
                socket.receive(request);                                   // blocks for a datagram

                ObjectInputStream in = new ObjectInputStream(
                    new ByteArrayInputStream(request.getData(), 0, request.getLength()));
                String query = (String) in.readObject();

                ByteArrayOutputStream bytes = new ByteArrayOutputStream();
                ObjectOutputStream out = new ObjectOutputStream(bytes);
                out.writeObject("Reply to: " + query);
                out.flush();
                byte[] data = bytes.toByteArray();

                DatagramPacket reply = new DatagramPacket(
                    data, data.length, request.getAddress(), request.getPort()); // back to the sender
                socket.send(reply);
            }
        }
    }
}
```
**Points to understand**
- **Serialise into a byte array** with `ByteArrayOutputStream` + `ObjectOutputStream`, and **deserialise** from the received bytes with `ByteArrayInputStream` + `ObjectInputStream` (use `getLength()`, not the full buffer length).
- A datagram **either arrives whole or not at all**, and there is **no reliability**: the application must add timeouts (`setSoTimeout`) and retries if it matters.
- **Object exchange over UDP:** the server cannot send first, because it doesn't yet know the client. The usual flow is: (1) the client sends a small **request datagram**; (2) the server **replies with the serialised object** using the sender's address and port from step 1; (3) the client modifies it and **sends it back in another datagram**; (4) the server receives and applies it. The whole serialised object must fit in a single datagram.

---
