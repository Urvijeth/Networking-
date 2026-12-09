# Inter-VLAN Routing, Trunk Ports & 802.1Q Tagging

## 1. What is Inter-VLAN Routing?

**Inter-VLAN routing** is the process of forwarding network traffic between different VLANs using a Layer 3 device (such as a router or a Layer 3 switch). Because each VLAN is a separate broadcast domain and IP subnet, a Layer 2 switch alone cannot route traffic between them.

---

## 2. Trunk Ports & Their Purpose

### Why Trunk Ports Are Needed
* In a very small network with only a few VLANs, it is possible to use a separate physical interface and cable for each VLAN between switches or between a switch and a router.
* As the number of VLANs grows, using one physical link per VLAN wastes switch interfaces—and routers rarely have enough physical ports to dedicate one to every VLAN.

### What is a Trunk Port?
A **trunk port** is a switch interface configured to carry traffic for **multiple VLANs simultaneously over a single physical link** (typically between two switches, or between a switch and a router).

| Port Type | Typical Connection | VLANs Carried | Frame Format |
| :--- | :--- | :--- | :--- |
| **Access Port** | Switch ↔ End Device (PC, Printer) | Single VLAN | Untagged |
| **Trunk Port** | Switch ↔ Switch / Switch ↔ Router | Multiple VLANs | Tagged (802.1Q) |

---

## 3. VLAN Tagging Protocols (ISL vs. IEEE 802.1Q)

When a switch sends frames from multiple VLANs across a single trunk link, it must **tag** each frame so the receiving switch or router knows which VLAN the frame belongs to.

There are two main trunking protocols:
* **ISL (Inter-Switch Link):** An older Cisco proprietary protocol created before 802.1Q. Modern Cisco equipment no longer supports it, and it is rarely used in real-world networks.
* **IEEE 802.1Q (`dot1q`):** The **industry-standard** VLAN tagging protocol created by the IEEE (Institute of Electrical and Electronics Engineers). This is the standard used in modern networks and the CCNA.

---

## 4. IEEE 802.1Q Encapsulation & Tag Structure

With **802.1Q**, the switch inserts a **4-byte (32-bit) tag** directly into the Ethernet frame between the **Source MAC** and **Type/Length** fields:

```text
| Preamble | SFD | Destination MAC | Source MAC | [ 802.1Q Tag (4 Bytes) ] | Type/Length | Data | FCS |
```

### Inside the 4-Byte (32-Bit) 802.1Q Tag

| Field | Size | Purpose |
| :--- | :--- | :--- |
| **TPID** (Tag Protocol Identifier) | `16 bits` | Identifies the frame as an 802.1Q-tagged frame (`0x8100`). |
| **TCI** (Tag Control Information) | `16 bits` | Contains three subfields: **PCP** (`3 bits`), **DEI** (`1 bit`), and **VID** (`12 bits`). |

---

## 5. VLAN ID (VID) & VLAN Ranges

The **VID (VLAN ID)** subfield inside the 802.1Q tag is **12 bits** long and identifies which VLAN the frame belongs to:

* **Total possible values:** $2^{12} = 4096$ (`0` – `4095`).
* **Reserved VLANs:** `0` and `4095` cannot be used.
* **Usable VLAN range:** **`1` – `4094`**, divided into two sections:
  * **Normal Range VLANs:** `1` – `1005`
  * **Extended Range VLANs:** `1006` – `4094` *(some older switches do not support this range, but modern switches do)*

---

## 6. Native VLAN

The **Native VLAN** is an 802.1Q feature (not supported in ISL) that defines how **untagged** traffic is handled on a trunk port:

* **Default:** **VLAN 1** on all trunk ports (can be manually changed per trunk port).
* **Sending:** The switch does **not** add an 802.1Q tag to frames belonging to the native VLAN.
* **Receiving:** When a switch receives an **untagged** frame on a trunk port, it assumes the frame belongs to the native VLAN.
* **Best Practice:** The native VLAN **must match** on both ends of a trunk link to prevent traffic misdirection and security issues.

---

## Hands-On Lab: 2-Switch VLAN & Trunk Configuration (SW1 & SW2)

### Port & VLAN Assignment

| Switch | Interface | Port Mode | VLAN / Role | Connected To |
| :--- | :--- | :--- | :--- | :--- |
| **SW1** | `Fa0/2` – `Fa0/3` | Access | VLAN 10 (`ENG`) | PC4, PC3 |
| **SW1** | `Fa0/4` – `Fa0/5` | Access | VLAN 30 (`SALES`) | PC5, PC6 |
| **SW1** | `Fa0/1` | Trunk (`802.1Q`) | Allowed: `10, 30` | SW2 `Fa0/1` |
| **SW2** | `Fa0/3` – `Fa0/4` | Access | VLAN 10 (`ENG`) | PC0, PC1 |
| **SW2** | `Fa0/5` | Access | VLAN 20 (`HR`) | PC2 |
| **SW2** | `Fa0/1` | Trunk (`802.1Q`) | Allowed: `10, 20, 30` | SW1 `Fa0/1` |
| **SW2** | `Fa0/2` | Trunk (`802.1Q`) | Allowed: `10, 20, 30` | Router0 `Gig0/0/0` |

---

### SWITCH 1 (SW1) Configuration
```cisco
enable
configure terminal
hostname SW1

vlan 10
 name ENG
vlan 30
 name SALES
exit

interface range fastEthernet 0/2 - 3
 switchport mode access
 switchport access vlan 10

interface range fastEthernet 0/4 - 5
 switchport mode access
 switchport access vlan 30

interface fastEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,30
end
write memory
```

---

### SWITCH 2 (SW2) Configuration
```cisco
enable
configure terminal
hostname SW2

vlan 10
 name ENG
vlan 20
 name HR
vlan 30
 name SALES
exit

interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 10

interface fastEthernet 0/5
 switchport mode access
 switchport access vlan 20

interface range fastEthernet 0/1 - 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
end
write memory
```

---

### Verification Commands
```cisco
show vlan brief
show interfaces trunk
```

## Router-on-a-Stick (ROAS)

**Router-on-a-Stick (ROAS)** is an inter-VLAN routing method used to route traffic between multiple VLANs using a **single physical interface** on both the router and the switch.

### How ROAS Works
* **Switch Side:** The switch interface connected to the router is configured as a regular **802.1Q trunk port**.
* **Router Side:** The single physical router interface is divided into logical **subinterfaces** (one per VLAN), each configured with an **802.1Q VLAN tag** and an **IP address** (the Default Gateway for that VLAN).
* **Incoming Traffic:** When a tagged frame arrives on the physical interface, the router processes it on the subinterface configured with that matching VLAN tag.
* **Outgoing Traffic:** When the router forwards a frame out of a subinterface, it tags the frame with that subinterface's configured VLAN ID before sending it back to the switch.

---

### Router0 Configuration (ROAS)

```cisco
enable
configure terminal
hostname Router0

! Enable the physical parent interface
interface gigabitEthernet 0/0/0
 no shutdown
exit

! Subinterface for VLAN 10 (ENG)
interface gigabitEthernet 0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

! Subinterface for VLAN 20 (HR)
interface gigabitEthernet 0/0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

! Subinterface for VLAN 30 (SALES)
interface gigabitEthernet 0/0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
end
write memory
```

### Verification Commands
```cisco
show ip interface brief
show ip route
```
![Inter-VLAN Topology](../images/inter-vlan.jpg)

