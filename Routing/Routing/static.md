# Static Routing

## 1. Routing Basics & Where Static Routing Fits

**Routing** is the process of selecting paths in a network along which to send network traffic. It is performed by devices called **routers**, which examine the destination IP address of incoming packets and use their routing table to determine the most efficient path across different networks.

```text
Routing
├── Static Routing (Manually configured by administrator)
└── Dynamic Routing (Routers learn routes automatically)
    ├── Distance-Vector (e.g., RIP)
    └── Link-State (e.g., OSPF)
```

---

## 2. What is Static Routing?

**Static routing** is a form of routing where network administrators manually configure and maintain the routes in a router's routing table. These routes are explicitly defined and do not automatically update unless the administrator modifies them.

### Key Characteristics of Static Routing
* **Manual Configuration:** Routes are entered manually using the `ip route` command on Cisco devices.
* **Administrative Distance (AD):** `1` — making static routes highly preferred over routes learned via dynamic routing protocols (e.g., OSPF `110`, RIP `120`).
* **Simplicity:** Easy to implement and manage in small, stable networks.
* **Security:** More secure than dynamic routing because routes are not advertised or learned from other devices, reducing the risk of rogue route injection.
* **Efficiency:** Consumes less router CPU and bandwidth since no routing protocol updates are exchanged.
* **Scalability Issue:** Does not scale well in large or complex networks, where manual configuration becomes time-consuming and error-prone.
* **Lack of Adaptability:** Cannot automatically adjust to topology changes or link failures; manual intervention is required to reroute traffic.

### When to Use Static Routing
* **Small, Simple Networks:** Topologies that rarely change.
* **Stub Networks:** A network connected to only one other router, where all traffic exits via a single path.
* **Default Routes:** Sending all traffic destined for unknown networks toward a single exit point (such as an edge router connected to the internet).
* **Security & Policy Control:** Enforcing the exact path traffic must take.

### Cisco IOS Syntax
```cisco
ip route <destination-network> <subnet-mask> <next-hop-ip>
```

---

## 3. Hands-On Lab: 6-Router Static Routing Topology (R1–R6)

A 6-router Cisco IOS topology connecting **PC0 (`192.168.1.0/24`)** and **PC1 (`192.168.2.0/24`)** across five `/30` transit links using manual static routes.

### IP Addressing Table

| Link / LAN | Network | Devices & Interfaces |
| :--- | :--- | :--- |
| PC0 LAN | `192.168.1.0/24` | PC0 ↔ R1 (`Gig0/0/1`: `192.168.1.1`) |
| R1 – R2 | `10.0.1.0/30` | R1 (`Gig0/0/0`: `10.0.1.1`) ↔ R2 (`Gig0/0/1`: `10.0.1.2`) |
| R2 – R3 | `10.0.2.0/30` | R2 (`Gig0/0/0`: `10.0.2.1`) ↔ R3 (`Gig0/0/1`: `10.0.2.2`) |
| R3 – R4 | `10.0.3.0/30` | R3 (`Gig0/0/0`: `10.0.3.1`) ↔ R4 (`Gig0/0/0`: `10.0.3.2`) |
| R4 – R5 | `10.0.4.0/30` | R4 (`Gig0/0/1`: `10.0.4.1`) ↔ R5 (`Gig0/0/0`: `10.0.4.2`) |
| R5 – R6 | `10.0.5.0/30` | R5 (`Gig0/0/1`: `10.0.5.1`) ↔ R6 (`Gig0/0/0`: `10.0.5.2`) |
| PC1 LAN | `192.168.2.0/24` | R6 (`Gig0/0/1`: `192.168.2.1`) ↔ PC1 |

---

## 4. Static Route Configurations (R1–R6)

### R1 (Next-Hop: R2 `10.0.1.2`)
```cisco
enable
configure terminal
ip route 10.0.2.0 255.255.255.252 10.0.1.2
ip route 10.0.3.0 255.255.255.252 10.0.1.2
ip route 10.0.4.0 255.255.255.252 10.0.1.2
ip route 10.0.5.0 255.255.255.252 10.0.1.2
ip route 192.168.2.0 255.255.255.0 10.0.1.2
end
write memory
```

### R2 (Left: `10.0.1.1` | Right: `10.0.2.2`)
```cisco
enable
configure terminal
ip route 192.168.1.0 255.255.255.0 10.0.1.1
ip route 10.0.3.0 255.255.255.252 10.0.2.2
ip route 10.0.4.0 255.255.255.252 10.0.2.2
ip route 10.0.5.0 255.255.255.252 10.0.2.2
ip route 192.168.2.0 255.255.255.0 10.0.2.2
end
write memory
```

### R3 (Left: `10.0.2.1` | Right: `10.0.3.2`)
```cisco
enable
configure terminal
ip route 192.168.1.0 255.255.255.0 10.0.2.1
ip route 10.0.1.0 255.255.255.252 10.0.2.1
ip route 10.0.4.0 255.255.255.252 10.0.3.2
ip route 10.0.5.0 255.255.255.252 10.0.3.2
ip route 192.168.2.0 255.255.255.0 10.0.3.2
end
write memory
```

### R4 (Left: `10.0.3.1` | Right: `10.0.4.2`)
```cisco
enable
configure terminal
ip route 192.168.1.0 255.255.255.0 10.0.3.1
ip route 10.0.1.0 255.255.255.252 10.0.3.1
ip route 10.0.2.0 255.255.255.252 10.0.3.1
ip route 10.0.5.0 255.255.255.252 10.0.4.2
ip route 192.168.2.0 255.255.255.0 10.0.4.2
end
write memory
```

### R5 (Left: `10.0.4.1` | Right: `10.0.5.2`)
```cisco
enable
configure terminal
ip route 192.168.1.0 255.255.255.0 10.0.4.1
ip route 10.0.1.0 255.255.255.252 10.0.4.1
ip route 10.0.2.0 255.255.255.252 10.0.4.1
ip route 10.0.3.0 255.255.255.252 10.0.4.1
ip route 192.168.2.0 255.255.255.0 10.0.5.2
end
write memory
```

### R6 (Next-Hop: R5 `10.0.5.1`)
```cisco
enable
configure terminal
ip route 10.0.4.0 255.255.255.252 10.0.5.1
ip route 10.0.3.0 255.255.255.252 10.0.5.1
ip route 10.0.2.0 255.255.255.252 10.0.5.1
ip route 10.0.1.0 255.255.255.252 10.0.5.1
ip route 192.168.1.0 255.255.255.0 10.0.5.1
end
write memory
```

---

## 5. Core Verification Commands

```cisco
show ip route static
show ip route
show ip interface brief
```

**End-to-End Test (from PC0 `192.168.1.10` to PC1 `192.168.2.10`):**
```text
ping 192.168.2.10
tracert 192.168.2.10
```

---

## 6. Lab Topology

![Static Routing Topology](../images/static.jpg)