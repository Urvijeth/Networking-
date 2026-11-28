# OSPF (Open Shortest Path First)

## 1. Routing Basics & Where OSPF Fits

**Routing** is the process that allows routers to communicate and forward packets between different networks.

```text
Routing
├── Static Routing (Manually configured)
└── Dynamic Routing (Routers learn routes automatically)
    ├── Distance-Vector (e.g., RIP)
    └── Link-State
        └── OSPF (Open Shortest Path First)
```

---

## 2. What is OSPF?

**OSPF** is a standardized, classless **Link-State** dynamic routing protocol designed to scale efficiently for larger networks.

### Link-State Characteristics
* Uses a **hierarchical network design** with **Areas**.
* Forms neighbor relationships (**adjacencies**) with directly connected routers in the same area.
* Advertises the status of directly connected links using **LSAs (Link-State Advertisements)** rather than hop-count distances.
* Sends **triggered updates** (only the change) when a link state changes, and refreshes LSAs every **30 minutes**.
* Sends traffic to multicast addresses **`224.0.0.5`** (All OSPF Routers) and **`224.0.0.6`** (All Designated Routers).
* Runs the **Dijkstra SPF (Shortest Path First)** algorithm to calculate the best loop-free path.
* **Classless protocol:** Supports **VLSM** (Variable Length Subnet Masking).

### Additional Key Specs
* **Protocol Support:** IP routing only.
* **Administrative Distance (AD):** `110`
* **Metric:** **Cost** (calculated from link bandwidth; no hop-count limit).

---

## 3. The Three OSPF Tables

| Table | Purpose |
| :--- | :--- |
| **Neighbor Table** | Lists all directly connected OSPF neighboring routers. |
| **Topology Table (LSDB)** | Link-State Database containing all LSAs and possible routes within an area. Identical on all routers in the same area. |
| **Routing Table** | Contains the best calculated route to each known network. |

---

## 4. How OSPF Works (3-Step Process)

1. **Neighbor Formation:** Routers discover adjacent peers by exchanging **Hello** packets.
2. **LSA Exchange & Flooding:** Routers exchange LSAs (networks, links, cost). When a new network is added, the router floods the LSA to all neighbors until every router in the area has an identical **LSDB**.
3. **Route Calculation:** Each router runs the **SPF algorithm** against its LSDB and installs the best routes into the routing table.

---

## 5. OSPF Areas, Router Types & Route Types

* **OSPF Area:** A logical group of routers that share the same LSDB.
* **Backbone Area (Area 0):** The core of an OSPF network. All other areas must connect to Area 0.

### Router Types
* **Internal Router:** All interfaces belong to the same area.
* **Backbone Router:** Has at least one interface connected to Area 0.
* **Area Border Router (ABR):** Connects multiple areas (e.g., Area 0 and Area 1).

### Route Types
* **Intra-Area (`O`):** Routes within the same area.
* **Inter-Area (`O IA`):** Routes learned from a different area via an ABR.

---

## 6. OSPF Neighbors & Router ID

Routers must form an **adjacency** by exchanging Hello packets (`224.0.0.5`) before sharing routing information.

### Router ID Selection Order
1. **Manually configured** (`router-id <x.x.x.x>`).
2. **Highest IP address** on any active **Loopback** interface.
3. **Highest IP address** on any active **Physical** interface.

### Hello & Dead Intervals
* **Broadcast / Point-to-Point:** Hello = `10s`, Dead = `40s` (default Dead = 4× Hello).
* **Non-Broadcast / Point-to-Multipoint:** Hello = `30s`, Dead = `120s`.

Per-interface timer adjustment:
```cisco
Router(config-if)# ip ospf hello-interval 15
Router(config-if)# ip ospf dead-interval 60
```

### Mandatory Parameters to Form a Neighbor Relationship
Both sides of a link must match on all of the following:
* Area ID
* Area Type (Standard, Stub, NSSA, etc.)
* Network Prefix & Subnet Mask
* Hello Interval & Dead Interval
* Network Type (Broadcast, Point-to-Point, etc.)
* Authentication (Type & Key/Password)

### Neighbor Table Contents
Built from Hello packets, the neighbor table tracks:
* Neighbor **Router ID**
* Current **State**
* Local **Interface** connected to the neighbor
* Remote **IP Address** of the neighbor

---

## 7. The 7 OSPF Neighbor States

1. **Down:** No Hello packets have been received from the neighbor.
2. **Init:** A Hello packet has been received, but two-way communication is not yet established.
3. **2-Way:** Bidirectional communication is established (the router sees its own Router ID inside the neighbor's Hello packet). **DR/BDR election** happens here.
4. **ExStart:** Routers prepare to exchange link-state data and establish a Master/Slave relationship.
5. **Exchange:** Routers exchange **DBDs (Database Descriptors)** summarizing their LSDBs.
6. **Loading:** Routers request and exchange missing **LSAs** to synchronize topology tables.
7. **Full:** Topology tables are completely synchronized. Neighbor roles display as:
   * **`FULL/DR`** – Neighbor is the Designated Router.
   * **`FULL/BDR`** – Neighbor is the Backup Designated Router.
   * **`FULL/DROther`** – Neighbor is neither DR nor BDR.

> **Note:** On multi-access (Ethernet) networks, routers only form `FULL` adjacencies with the **DR** and **BDR**. Two `DROther` routers remain in the **`2-Way`** state—this is normal OSPF behavior.

---

## 8. Hands-On Lab: Multi-Area OSPF (R1–R6)

A 6-router Cisco IOS topology spanning **Area 0 (Backbone)**, **Area 1**, and **Area 2**, with **R3** and **R4** acting as ABRs.

### IP Addressing & Area Design

| Link / LAN | Network | OSPF Area | Devices |
| :--- | :--- | :--- | :--- |
| PC0 LAN | `192.168.1.0/24` | Area 1 | PC0 ↔ R1 (`Gig0/0/1`) |
| R1 – R2 | `10.0.1.0/30` | Area 1 | R1 (`Gig0/0/0`) ↔ R2 (`Gig0/0/1`) |
| R2 – R3 | `10.0.2.0/30` | Area 1 | R2 (`Gig0/0/0`) ↔ R3 (`Gig0/0/1`) |
| R3 – R4 | `10.0.3.0/30` | Area 0 | R3 (`Gig0/0/0`) ↔ R4 (`Gig0/0/0`) |
| R4 – R5 | `10.0.4.0/30` | Area 2 | R4 (`Gig0/0/1`) ↔ R5 (`Gig0/0/0`) |
| R5 – R6 | `10.0.5.0/30` | Area 2 | R5 (`Gig0/0/1`) ↔ R6 (`Gig0/0/0`) |
| PC1 LAN | `192.168.2.0/24` | Area 2 | R6 (`Gig0/0/1`) ↔ PC1 |

### 7 Troubleshooting Scenarios Practiced

1. **Area ID Mismatch (R2 ↔ R3):** Diagnosed `%OSPF-4-ERRRCV` logs and restored `10.0.2.0/30` to Area 1 on R3.
2. **Hello & Dead Timer Mismatch (R3 ↔ R4):** Identified silent neighbor drops using `show ip ospf interface` and reset timers to default (`10s`/`40s`).
3. **Subnet Mask Mismatch (R4 ↔ R5):** Resolved `/24` vs `/30` mismatch where direct pings succeeded (`5/5`) while OSPF adjacency dropped.
4. **Accidental Passive Interface (R1 ↔ R2):** Spotted blocked Hellos via `show ip protocols` and moved `passive-interface` to the PC0 LAN port (`Gig0/0/1`).
5. **Duplicate Router ID (R4 ↔ R5):** Resolved conflicting Router ID (`4.4.4.4`) and ran `clear ip ospf process`.
6. **Wrong Wildcard Mask (R6 LAN):** Fixed `0.0.0.0` wildcard mask preventing `192.168.2.0/24` from being advertised while all neighbors stayed `FULL`.
7. **MD5 Authentication Mismatch (R3 ↔ R4):** Matched MD5 authentication type, key ID (`1`), and password across the Area 0 backbone link.

### Core Verification Commands
```cisco
show ip ospf neighbor
show ip ospf interface brief
show ip ospf interface <interface>
show ip protocols
show ip route ospf
```

---

## Lab Topology

![Multi-Area OSPF Topology](images/topo.jpg)