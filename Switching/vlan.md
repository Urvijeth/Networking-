# VLAN (Virtual Local Area Network)

## 1. What is a LAN?

A **LAN (Local Area Network)** is a group of devices (PCs, switches, printers, servers) connected within a limited physical area—such as an office, building, or campus—that share the same **broadcast domain**.

By default, every port on an unconfigured switch belongs to a single LAN (**VLAN 1**). When one device sends a broadcast packet (such as an ARP request), the switch floods it out of every other port.

---

## 2. What is a VLAN?

A **VLAN (Virtual Local Area Network)** is a logical subdivision of a physical switch into multiple isolated Layer 2 networks.

* Devices in the **same VLAN** can communicate directly through the switch as if they were on their own dedicated physical switch.
* Devices in **different VLANs** cannot communicate with each other at Layer 2—even if they are plugged into the exact same switch. (Communication between different VLANs requires a Layer 3 device such as a router or Layer 3 switch.)

```text
Physical Switch (Switch0)
├── VLAN 10 (IT)       -> PC4, PC5
├── VLAN 20 (HR)       -> PC0, PC1
└── VLAN 30 (Finance)  -> PC2, PC3
```

---

## 3. Broadcast Domains in a VLAN

A **broadcast domain** is the area of a network where a broadcast frame is forwarded.

* **Without VLANs:** One switch = **1 large broadcast domain**. Every broadcast reaches every connected device, wasting bandwidth and CPU.
* **With VLANs:** **1 VLAN = 1 separate broadcast domain**. A broadcast sent by a PC in **VLAN 10 (IT)** is only forwarded to other ports in **VLAN 10**—it never reaches **VLAN 20 (HR)** or **VLAN 30 (Finance)**.

---

## 4. Purpose & Advantages of VLANs

* **Security & Isolation:** Sensitive departments (like Finance or HR) are isolated from general users or guest networks, limiting unauthorized access and lateral movement.
* **Reduced Broadcast Traffic:** Splitting one large broadcast domain into smaller ones cuts unnecessary network noise and improves overall performance.
* **Cost Efficiency:** Eliminates the need to buy separate physical switches for each department.
* **Flexible Management:** Users can be grouped by department or function regardless of their physical location in the building.
* **Easier Troubleshooting:** Layer 2 issues (such as broadcast storms or loops) are contained within a single VLAN instead of affecting the entire network.

---

## 5. Hands-On Lab: 3-Department VLAN Isolation (Switch0)

A single-switch Cisco IOS lab separating **IT (VLAN 10)**, **HR (VLAN 20)**, and **Finance (VLAN 30)** at Layer 2.

### IP Addressing & Port Assignment

| Department | VLAN ID | Network | Device | Switch Port | PC IP Address |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **IT** | `10` | `192.168.10.0/24` | PC4 | `Fa0/1` | `192.168.10.10` |
| **IT** | `10` | `192.168.10.0/24` | PC5 | `Fa0/6` | `192.168.10.11` |
| **HR** | `20` | `192.168.20.0/24` | PC0 | `Fa0/4` | `192.168.20.10` |
| **HR** | `20` | `192.168.20.0/24` | PC1 | `Fa0/5` | `192.168.20.11` |
| **Finance** | `30` | `192.168.30.0/24` | PC2 | `Fa0/2` | `192.168.30.10` |
| **Finance** | `30` | `192.168.30.0/24` | PC3 | `Fa0/3` | `192.168.30.11` |

### Switch0 Configuration
```cisco
enable
configure terminal
hostname Switch0

vlan 10
 name IT
vlan 20
 name HR
vlan 30
 name Finance
exit

interface range fastEthernet 0/1, fastEthernet 0/6
 switchport mode access
 switchport access vlan 10

interface range fastEthernet 0/4 - 5
 switchport mode access
 switchport access vlan 20

interface range fastEthernet 0/2 - 3
 switchport mode access
 switchport access vlan 30
end
write memory
```

### Verification Commands
```cisco
show vlan brief
show interfaces status
show interfaces fastEthernet 0/1 switchport
```

**Connectivity Test:**
* **Same VLAN (`PC4` → `PC5`):** `ping 192.168.10.11` → **Success**
* **Different VLAN (`PC4` → `PC0`):** `ping 192.168.20.10` → **Request timed out** (confirms VLAN isolation)

---

## 6. Lab Topology

![VLAN Topology](../images/Vlan.jpg)