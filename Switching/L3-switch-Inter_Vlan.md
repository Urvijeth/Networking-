# Inter-VLAN Routing Using a Layer 3 Switch (SVI)

## 1. What is a Layer 3 (Multilayer) Switch?

A **Layer 3 (Multilayer) Switch** is a switch that is **Layer 3 aware** and capable of performing both **Layer 2 switching** and **Layer 3 routing** in a single device.

### Key Capabilities
* **Switching & Routing:** Forwards frames within a VLAN at Layer 2 and routes packets between different VLANs/subnets at Layer 3.
* **IP Addressing on Interfaces:** Supports assigning IP addresses to interfaces just like a router (using routed ports via `no switchport` or virtual VLAN interfaces).
* **Virtual Interfaces (SVIs):** Allows you to create a virtual interface for each VLAN and assign an IP address to it.
* **Routing Table Support:** Supports static routes, default routes, and dynamic routing protocols (such as OSPF) just like a standard router.
* **Inter-VLAN Routing:** Performs hardware-based inter-VLAN routing internally without needing an external router.

---

## 2. Inter-VLAN Routing via SVI

An **SVI (Switch Virtual Interface)** is a logical Layer 3 interface created on a multilayer switch for a specific VLAN (`interface vlan <id>`).

### How It Works
* **Default Gateway:** Each PC is configured to use its VLAN's **SVI IP address** (not an external router) as its Default Gateway.
* **Internal Routing:** When a PC sends traffic to a different subnet/VLAN, it sends the packet to the multilayer switch's SVI.
* **Fast Forwarding:** The switch checks its routing table and routes the packet directly to the destination VLAN internally—eliminating the single-link bottleneck of Router-on-a-Stick.

### Requirements for an SVI to Come Up (`up/up`)
1. The VLAN must exist in the switch's VLAN database (`vlan <id>`).
2. At least one active (`up`) access or trunk port must be carrying that VLAN.
3. The SVI must not be shut down (`no shutdown`).

---

## 3. Layer 3 Switch (SVI) vs. Router-on-a-Stick (ROAS)

| Feature | Router-on-a-Stick (ROAS) | Layer 3 Switch (SVI) |
| :--- | :--- | :--- |
| **Routing Device** | External Router | Multilayer Switch (e.g., Cisco 3560 / 3650) |
| **Default Gateway** | Router Subinterface (`Gig0/0/0.10`) | Switch Virtual Interface (`Vlan10`) |
| **Performance** | Limited by single physical trunk link | Faster (hardware-based ASIC routing) |
| **Best Used In** | Small networks / CCNA labs | Medium to large enterprise networks |

---

## Hands-On Lab: Inter-VLAN Routing via Layer 3 Switch (SVI) & Router 1

### IP Addressing & Interface Summary

| Device | Interface | Role / Mode | IP Address / Mask |
| :--- | :--- | :--- | :--- |
| **Router 1 (R1)** | `Gig0/0/0` | Routed Link to SW2 | `192.168.1.194 /30` (`255.255.255.252`) |
| **L3 Switch (SW2)** | `Fa0/5` | Routed Port (`no switchport`) | `192.168.1.193 /30` (`255.255.255.252`) |
| **L3 Switch (SW2)** | `Fa0/1` | 802.1Q Trunk to SW1 | Allowed VLANs: `10, 20, 30` |
| **L3 Switch (SW2)** | `Fa0/3` – `Fa0/4` | Access Port — VLAN 10 (`ENG`) | Connected to PC0, PC1 |
| **L3 Switch (SW2)** | `Fa0/2` | Access Port — VLAN 20 (`HR`) | Connected to PC2 |
| **L3 Switch (SW2)** | `Vlan 10` (SVI) | Default Gateway — `ENG` | `192.168.1.62 /26` (`255.255.255.192`) |
| **L3 Switch (SW2)** | `Vlan 20` (SVI) | Default Gateway — `HR` | `192.168.1.126 /26` (`255.255.255.192`) |
| **L3 Switch (SW2)** | `Vlan 30` (SVI) | Default Gateway — `SALES` | `192.168.1.190 /26` (`255.255.255.192`) |

---

### Step 1: Router 1 (R1) Configuration

> **Note:** If you are reusing **Router 1** from the previous **Router-on-a-Stick (ROAS)** lab, remove the old subinterfaces first before applying the new routed link configuration.

```cisco
enable
configure terminal
hostname R1

! 1. Remove old ROAS subinterfaces (if reusing Router 1)
no interface gigabitEthernet 0/0/0.10
no interface gigabitEthernet 0/0/0.20
no interface gigabitEthernet 0/0/0.30

! 2. Configure Gig0/0/0 as a point-to-point routed link to SW2
interface gigabitEthernet 0/0/0
 ip address 192.168.1.194 255.255.255.252
 no shutdown
exit

! 3. Add static routes back to the VLAN subnets via SW2 (192.168.1.193)
ip route 192.168.1.0 255.255.255.192 192.168.1.193
ip route 192.168.1.64 255.255.255.192 192.168.1.193
ip route 192.168.1.128 255.255.255.192 192.168.1.193
end
write memory
```

---

### Step 2: Layer 3 Switch (SW2) Configuration

```cisco
enable
configure terminal
hostname SW2

! 1. Enable Layer 3 routing
ip routing

! 2. Create VLANs
vlan 10
 name ENG
vlan 20
 name HR
vlan 30
 name SALES
exit

! 3. Configure Access Ports
interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 10

interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
exit

! 4. Configure Trunk Port to SW1 (dot1q encapsulation required on L3 switches)
interface fastEthernet 0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
exit

! 5. Configure Routed Port to Router 1
interface fastEthernet 0/5
 no switchport
 ip address 192.168.1.193 255.255.255.252
 no shutdown
exit

! 6. Configure SVIs (Default Gateways for each VLAN)
interface vlan 10
 ip address 192.168.1.62 255.255.255.192
 no shutdown

interface vlan 20
 ip address 192.168.1.126 255.255.255.192
 no shutdown

interface vlan 30
 ip address 192.168.1.190 255.255.255.192
 no shutdown
exit

! 7. Configure Default Route to Router 1
ip route 0.0.0.0 0.0.0.0 192.168.1.194
end
write memory
```

---

### Step 3: Verification Commands

```cisco
! Run on both R1 and SW2
show ip interface brief
show ip route

! Run on SW2 only
show interfaces trunk
show vlan brief
```

##  Lab Topology

![L3 Switch Inter-VLAN Topology](../images/l3-switch.jpg)