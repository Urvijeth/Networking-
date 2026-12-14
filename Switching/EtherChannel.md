# EtherChannel (Link Aggregation)

## 1. Why We Need EtherChannel (The Problem)

In a typical campus network, end hosts (PCs, printers, phones) connect to an **Access Layer Switch (`ASW1`)**, which then connects upward to a **Distribution Layer Switch (`DSW1`)**.

### Problem 1: Oversubscription & Congestion
* **Oversubscription** occurs when the combined bandwidth of the ports connected to end hosts is greater than the bandwidth of the uplink(s) to the distribution switch.
* *Example:* If 40 PCs (at `1 Gbps` each = `40 Gbps` total) share a single `1 Gbps` uplink from `ASW1` to `DSW1`, the uplink becomes heavily congested during peak traffic.

### Problem 2: Spanning Tree Protocol (STP) Blocks Extra Links
* If you simply connect multiple physical cables between `ASW1` and `DSW1` to increase bandwidth, **STP detects a Layer 2 loop** and blocks all links except one.
* The extra cables sit completely unused unless the single active link fails—so you get redundancy, **not** extra bandwidth.

---

## 2. What is EtherChannel?

**EtherChannel** (also called a **Port Channel** or **LAG — Link Aggregation Group**) is a technology that bundles multiple physical switch interfaces together to act as **one single logical interface**.

### Key Benefits
* **Higher Bandwidth:** Combines the speed of all bundled links (e.g., four `1 Gbps` links = `4 Gbps` logical link).
* **No STP Blocking:** Because STP treats the entire EtherChannel as **one single interface**, all physical member links stay in a **Forwarding** state without causing Layer 2 loops.
* **Built-in Redundancy & Fast Failover:** If one physical cable in the bundle fails, traffic automatically shifts to the remaining active links in milliseconds—without waiting for STP recalculation.
* **Simplified Configuration:** Settings (like trunking and allowed VLANs) applied to the logical `Port-channel` interface automatically apply to all physical member ports.

### Port Limits
* Up to **8 active interfaces** can be bundled into a single EtherChannel.
* **LACP** allows you to configure up to **16 interfaces** in a group—**8 active** and **8 in standby mode** waiting to take over if an active link fails.

---

## 3. EtherChannel Protocols (3 Methods)

There are three ways to form an EtherChannel on Cisco switches:

| Method | Standard / Owner | How It Works |
| :--- | :--- | :--- |
| **LACP** *(Link Aggregation Control Protocol)* | **IEEE 802.3ad** *(Industry Standard)* | Dynamically negotiates EtherChannel creation and maintenance between switches (works across Cisco and non-Cisco devices). **Recommended in modern networks.** |
| **PAgP** *(Port Aggregation Protocol)* | **Cisco Proprietary** | Dynamically negotiates EtherChannel creation and maintenance (works only between Cisco switches). |
| **Static EtherChannel** | Manual (`on`) | Uses **no negotiation protocol**—ports are manually forced into an EtherChannel bundle. |

---

# Layer 2 EtherChannel (Link Aggregation)

## 1. What is a Layer 2 EtherChannel?

A **Layer 2 EtherChannel** (also called a **Port Channel** or **LAG — Link Aggregation Group**) bundles multiple physical Layer 2 switchports (`2` to `8` active links) between two switches into **one single logical Layer 2 interface** (`Port-channel`).

### Why Use Layer 2 EtherChannel?
* **Eliminates Uplink Congestion (Oversubscription):** When many end hosts on an Access Switch (`ASW1`) share a single uplink to a Distribution Switch (`DSW1`), oversubscription causes congestion. Bundling multiple links multiplies available uplink bandwidth (e.g., four `1 Gbps` ports = `4 Gbps` logical link).
* **Prevents STP from Blocking Links:** Normally, connecting multiple cables between two switches creates a Layer 2 loop, causing **Spanning Tree Protocol (STP)** to block all links except one. STP treats a Layer 2 EtherChannel as **one single interface**, keeping all member links in a **Forwarding** state.
* **Sub-Second Redundancy:** If one physical cable in the bundle fails, traffic automatically shifts across the remaining active member ports without waiting for STP convergence.
* **Layer 2 Operation:** All member ports and the `Port-channel` interface operate at Layer 2 (`switchport` mode `access` or `trunk`) with no IP address assigned (`unassigned`).

---

## 2. Mandatory Requirements for Layer 2 EtherChannel

Before bundling interfaces into a Layer 2 EtherChannel, **all member ports on both switches must match** these settings:

1. **Speed & Duplex:** Same interface speed (e.g., `1 Gbps`) and duplex (`full`).
2. **Switchport Mode:** All ports must be either **Access** or **Trunk** (never mixed).
3. **VLAN Settings:**
   * **Access EtherChannel:** Same access VLAN on all member ports.
   * **Trunk EtherChannel:** Same **allowed VLANs**, same **native VLAN**, and same **802.1Q encapsulation**.

---

## 3. How `channel-group` Configuration Works

### Command Syntax
```cisco
SW(config-if)# channel-group <number> mode <mode>
```

* When you enter `channel-group 1 mode ...` on physical interfaces, Cisco IOS automatically creates the logical interface **`Port-channel 1`**.
* **Channel-Group Number Rule:**
  * The channel-group number **must match** on all member interfaces on the **same switch** (e.g., `G0/0 - 3` on `ASW1` all use `channel-group 1`).
  * The channel-group number **does NOT have to match** on the neighboring switch (`channel-group 1` on `ASW1` can form an EtherChannel with `channel-group 2` on `DSW1`).

### Available Modes (`channel-group 1 mode ?`)

| Mode | Protocol | Behavior |
| :--- | :--- | :--- |
| **`active`** | LACP (IEEE 802.3ad) | Enable LACP unconditionally (actively sends LACP packets). |
| **`passive`** | LACP (IEEE 802.3ad) | Enable LACP only if an LACP device is detected (waits passively). |
| **`desirable`** | PAgP (Cisco Proprietary) | Enable PAgP unconditionally (actively sends PAgP packets). |
| **`auto`** | PAgP (Cisco Proprietary) | Enable PAgP only if a PAgP device is detected (waits passively). |
| **`on`** | Static (No Protocol) | Enable EtherChannel unconditionally without negotiation. |

---

## 4. Method 1: LACP Configuration (IEEE 802.3ad — Recommended)

**LACP (Link Aggregation Control Protocol)** is the industry-standard protocol (IEEE `802.3ad`) supported by Cisco and non-Cisco switches. It supports up to **16 ports** per group (**8 active** + **8 standby**).

### LACP Mode Combinations

| ASW1 Mode | DSW1 Mode | Result |
| :--- | :--- | :--- |
| `active` | `active` | **EtherChannel forms** |
| `active` | `passive` | **EtherChannel forms** |
| `passive` | `passive` | **No EtherChannel** |

### CLI Configuration (`ASW1` & `DSW1`)
```cisco
enable
configure terminal

! 1. Group physical interfaces G0/0 - G0/3 into Port-channel 1 using LACP
interface range gigabitEthernet 0/0 - 3
 channel-group 1 mode active
exit

! 2. Configure Layer 2 trunking on the logical Port-channel 1 interface
interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
end
write memory
```
*(Note: On `DSW1`, you can use either `mode active` or `mode passive`. On Layer 2-only switches like the Cisco 2960, omit `switchport trunk encapsulation dot1q`.)*

---

## 5. Method 2: PAgP Configuration (Cisco Proprietary)

**PAgP (Port Aggregation Protocol)** is Cisco's proprietary negotiation protocol and works only between Cisco switches (supports up to **8 active ports**).

### PAgP Mode Combinations

| ASW1 Mode | DSW1 Mode | Result |
| :--- | :--- | :--- |
| `desirable` | `desirable` | **EtherChannel forms** |
| `desirable` | `auto` | **EtherChannel forms** |
| `auto` | `auto` | **No EtherChannel** |

### CLI Configuration (`ASW1` & `DSW1`)
```cisco
enable
configure terminal

! 1. Group physical interfaces G0/0 - G0/3 into Port-channel 1 using PAgP
interface range gigabitEthernet 0/0 - 3
 channel-group 1 mode desirable
exit

! 2. Configure Layer 2 trunking on the logical Port-channel 1 interface
interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
end
write memory
```
*(Note: On `DSW1`, you can use either `mode desirable` or `mode auto`.)*

---

## 6. Method 3: Static EtherChannel Configuration (`on` Mode)

**Static EtherChannel** forces interfaces into a bundle without sending LACP or PAgP negotiation packets.

### Static Mode Rule
* **`on` + `on` = EtherChannel**
* **`on` mode ONLY works with `on` mode.** Combining `on` + `desirable` or `on` + `active` will **not** form an EtherChannel.

### CLI Configuration (Both `ASW1` & `DSW1`)
```cisco
enable
configure terminal

! 1. Force physical interfaces G0/0 - G0/3 into Port-channel 1
interface range gigabitEthernet 0/0 - 3
 channel-group 1 mode on
exit

! 2. Configure Layer 2 trunking on the logical Port-channel 1 interface
interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
end
write memory
```

---
## 8. Layer 3 EtherChannel (Routed Port Channel)

A **Layer 3 EtherChannel** bundles multiple physical interfaces on a **Layer 3 (Multilayer) Switch** or **Router** into **one single logical routed interface** (`Port-channel`) with an **IP address** assigned directly to it.

### Key Points
* **Supported Devices:** Works only on **Layer 3 (Multilayer) Switches** and **Routers** (not on Layer 2-only switches like the Cisco 2960).
* **No Spanning Tree (STP):** Because the link operates at Layer 3 (`no switchport`), **STP does not run** on a Layer 3 EtherChannel.
* **Routing Protocols:** You can run static routes or dynamic routing protocols (such as **OSPF** or **EIGRP**) directly over the `Port-channel` interface.
* **Critical Configuration Rule:** You must convert the physical member interfaces to routed ports using **`no switchport`** *before* adding them to the `channel-group`, and assign the **IP address** to the logical `Port-channel` interface (never to the physical ports).

## 9. Difference Between Layer 2 & Layer 3 EtherChannel

| Feature | Layer 2 EtherChannel | Layer 3 EtherChannel |
| :--- | :--- | :--- |
| **OSI Layer** | **Layer 2** (Data Link) | **Layer 3** (Network) |
| **Supported Devices** | Layer 2 switches & Multilayer switches | Multilayer (Layer 3) switches & Routers |
| **Port Mode Command** | `switchport` (`access` or `trunk`) | `no switchport` (Routed port) |
| **IP Address** | **None** (`unassigned`) | **Assigned directly** to `interface port-channel` |
| **Spanning Tree (STP)** | **Runs** on `Port-channel` (treated as 1 link) | **Disabled** (STP does not run on routed ports) |
| **How Traffic Forwards** | Uses **MAC Address Table** & **802.1Q VLAN tags** | Uses **IP Routing Table** (Static / OSPF / EIGRP) |
| **Common Use Case** | Access Switch ↔ Distribution Switch trunks | Distribution Switch ↔ Core Switch / Router links |
| **`show etherchannel summary` Flag** | **`SU`** (`S` = Layer 2, `U` = In Use) | **`RU`** (`R` = Layer 3, `U` = In Use) |