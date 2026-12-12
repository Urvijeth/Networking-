# STP (Spanning Tree Protocol)

## 1. Why Network Redundancy Matters (Where STP is Used)

Modern networks are expected to operate **24/7/365**, where even a short outage can disrupt business operations. To prevent a single cable or switch failure from taking down the network, engineers design **redundant connections** (backup links and backup switches) so traffic can fail over automatically with minimal downtime.

* **Where STP is used:** On **Layer 2 switches** whenever redundant physical paths exist between switches (for example, a triangle topology of `SW1`, `SW2`, and `SW3`).
* **The Catch:** While redundant links improve availability at Layer 2, they also create **Layer 2 loops**—which is why **STP** is essential.

---

## 2. What Happens If There Is No STP?

Without STP to manage redundant switch links, a Layer 2 loop causes three major problems:

### 1. Broadcast Storms
* Unlike IPv4/IPv6 headers, an **Ethernet frame header does not have a TTL (Time to Live) field** to expire looping packets.
* When a host sends a broadcast frame (such as an **ARP Request** to `FFFF.FFFF.FFFF`), every switch floods it out of all ports except the one it arrived on.
* In a loop, these broadcast frames circulate endlessly, multiplying until link bandwidth and switch CPUs are 100% saturated and legitimate traffic can no longer use the network.

### 2. MAC Address Flapping (MAC Table Instability)
* Switches dynamically learn source MAC addresses by recording the port each frame arrives on.
* When looping frames with the **same source MAC address** repeatedly arrive on different switchports, the switch continuously updates and overwrites the port entry in its MAC address table—a condition called **MAC Address Flapping**.

### 3. Duplicate Frame Delivery
* Multiple copies of the same unicast frame can loop around and be delivered repeatedly to the destination device, confusing upper-layer applications.

---

## 3. What is STP & How Does It Work?

**STP (Spanning Tree Protocol)**—defined by the **IEEE 802.1D** standard—is a Layer 2 protocol that prevents loops in redundant switched networks while keeping backup paths ready in case of failure.

* **Enabled by Default:** Switches from **all vendors** run STP by default.
* **Single Loop-Free Path:** STP calculates a loop-free logical topology by deciding which ports should **forward** traffic and which redundant ports should be placed in a **blocking** state.
* **Automatic Failover:** Blocked ports act as standby backups. If an active forwarding link fails, STP automatically transitions a blocked port into the **forwarding** state to restore connectivity.

### Forwarding vs. Blocking Ports

| Port State | Normal User Traffic | STP Messages (BPDUs) | Role |
| :--- | :--- | :--- | :--- |
| **Forwarding** | Sends and receives normally | Sends and receives | Active path in the network |
| **Blocking** | Blocked (dropped) | Sends and receives only | Standby backup path (prevents loops) |

---

## 4. How Switches Discover Each Other (BPDUs)

STP-enabled switches communicate using special control frames called **BPDUs (Bridge Protocol Data Units)**:

* **Hello Timer (2 Seconds):** By default, switches send a **Hello BPDU** out of every interface once every **2 seconds**.
* **Switch Detection:** When a switch receives a Hello BPDU on a port, it knows that port is connected to **another switch**.
* **End Devices:** Routers, PCs, and servers do not use STP and do not send Hello BPDUs, so switches know those ports lead to endpoints rather than switch-to-switch loops.

---

## 5. Cisco IOS Verification Commands

```cisco
! View STP root bridge, port roles, and port states (FWD / BLK)
show spanning-tree

! View a summary of STP mode and active VLANs
show spanning-tree summary

! View STP details for a specific VLAN
show spanning-tree vlan 10
```
# STP Root Bridge Election & Port Roles

## 1. How the Root Bridge (Root Switch) is Elected

To build a loop-free network, STP first elects one central switch to act as the **Root Bridge** (Root Switch)[cite: 33]. Every other switch calculates its shortest path to reach this root bridge[cite: 33].

### How Switches Compare Each Other: The Bridge ID (BID)
Switches exchange **BPDUs (Bridge Protocol Data Units)** containing a **Bridge ID** field[cite: 33]. **The switch with the lowest Bridge ID becomes the Root Bridge[cite: 33].**

The **Bridge ID (8 bytes / 64 bits)** is made of two parts[cite: 34]:

| Field | Size | Details |
| :--- | :--- | :--- |
| **Bridge Priority** | `16 bits` (`2 bytes`) | Default is **`32768`** on all switches (configurable in multiples of `4096`: `0`, `4096`, `8192` ... `61440`)[cite: 34]. |
| **MAC Address** | `48 bits` (`6 bytes`) | The switch's burned-in hardware MAC address[cite: 34]. |

> **Why Cisco switches show Priority `32769` for VLAN 1:**
> Modern Cisco switches use **PVST+ (Per-VLAN Spanning Tree Plus)** and split the 16-bit Bridge Priority into a **4-bit Priority** + **12-bit Extended System ID (VLAN ID)**[cite: 34, 35].
> * Default Priority (`32768`) + VLAN `1` = **`32769`**[cite: 34, 35]
> * Default Priority (`32768`) + VLAN `10` = **`32778`**

### Root Bridge Tie-Breaker Rule
1. **Lowest Bridge Priority wins first**[cite: 34].
2. **If all switches have the default priority (`32768` / `32769`), the lowest MAC address wins** as the tie-breaker[cite: 34]. *(Because older switches usually have lower MAC addresses, leaving STP on defaults can accidentally elect an old, slow switch as the Root Bridge!)*

### What Happens During & After Election?
* **At Power-On:** Every switch assumes *it* is the Root Bridge and sends BPDUs claiming itself as root[cite: 36].
* **Superior BPDUs:** A switch only gives up its root claim when it receives a **superior BPDU** (a BPDU advertising a lower Bridge ID)[cite: 36].
* **After Convergence:** Once all switches agree on the Root Bridge, **only the Root Bridge generates original BPDUs** (every 2 seconds)[cite: 36]. Non-root switches simply forward those BPDUs[cite: 36].
* **Root Bridge Ports:** **All interfaces on the Root Bridge are placed in a Forwarding state** (they are all **Designated Ports**)[cite: 33, 35].

---

## 2. STP Interface Speed & Path Cost

STP uses **interface cost** to determine the fastest path to the Root Bridge (faster link = lower cost)[cite: 37, 38]:

| Interface Speed | STP Cost (IEEE 802.1D) |
| :--- | :--- |
| **10 Mbps** (Ethernet) | `100` |
| **100 Mbps** (FastEthernet) | `19` |
| **1 Gbps** (GigabitEthernet) | `4` |
| **10 Gbps** (10GigabitEthernet) | `2` |

*(Note: **Root Cost** is the total cumulative cost of all links along the path from a switch back to the Root Bridge[cite: 38].)*

---

## 3. The 3-Step STP Election Process

STP determines every port's role and state in **three exact steps**[cite: 42]:

### Step 1: Elect the Root Bridge
* **Winner:** The switch with the **lowest Bridge ID** (Lowest Priority → Lowest MAC)[cite: 34, 42].
* **Port Role:** **All** ports on the Root Bridge become **Designated Ports (`D`)** in the **Forwarding** state[cite: 35, 42].

### Step 2: Select One Root Port on Each Non-Root Switch
* Every remaining (non-root) switch selects **exactly ONE** interface as its **Root Port (`R`)**—its best path to reach the Root Bridge (**Forwarding** state)[cite: 38, 42].
* The port directly across from a Root Port is **always** a **Designated Port (`D`)**[cite: 39, 42].
* **Root Port Tie-Breakers (in order):**
  1. **Lowest Root Cost** to the Root Bridge[cite: 40, 42]
  2. **Lowest Neighbor Bridge ID** (if two paths have the exact same root cost)[cite: 40, 42]
  3. **Lowest Neighbor Port ID** (e.g., `G0/0` beats `G0/1` if connected via parallel links to the same neighbor switch)[cite: 40, 42]

### Step 3: Select Designated & Non-Designated Ports on Remaining Links
* Every network segment (collision domain) between switches must have **one Designated Port (`D`)**[cite: 41, 42].
* For any remaining link that does not have a Root Port yet, one side becomes **Designated (`D` — Forwarding)** and the other side becomes **Non-Designated (`BLK` — Blocking)** to break the loop[cite: 41, 42].
* **Designated Port Tie-Breakers (in order):**
  1. Interface on the switch with the **lowest Root Cost**[cite: 41, 42]
  2. Interface on the switch with the **lowest Bridge ID** (if Root Cost is tied)[cite: 41, 42]
  3. The losing port becomes **Non-Designated (Blocking)**[cite: 41, 42].

---

## 4. Step-by-Step Topology Example (`SW1`, `SW2`, `SW3`)

Assume three switches are connected in a triangle with `1 Gbps` links (`Cost = 4`) and default priority `32769` (VLAN 1)[cite: 37, 41]:
* **SW1:** `Pri: 32769`, `MAC: A.A.A`[cite: 41]
* **SW2:** `Pri: 32769`, `MAC: B.B.B`[cite: 41]
* **SW3:** `Pri: 32769`, `MAC: C.C.C`[cite: 41]

1. **Root Bridge Election:**
   * All three switches tie on priority (`32769`)[cite: 41].
   * **SW1** has the lowest MAC (`A.A.A`), so **SW1 becomes the Root Bridge**[cite: 34, 41].
   * All ports on **SW1** (`G0/0`, `G0/1`, `G0/2`) become **Designated Ports (`D` — Forwarding)**[cite: 41].

2. **Root Port Selection (on SW2 and SW3):**
   * **On SW2:** `G0/1` leads directly to SW1 (`Cost = 4`), whereas going through SW3 (`G0/0`) costs `4 + 4 = 8`[cite: 37, 41]. **SW2 `G0/1` becomes the Root Port (`R`)**[cite: 41].
   * **On SW3:** `G0/0` leads directly to SW1 (`Cost = 4`), whereas going through SW2 (`G0/1`) costs `4 + 4 = 8`[cite: 37, 41]. **SW3 `G0/0` becomes the Root Port (`R`)**[cite: 41].

3. **Remaining Link Between SW2 (`G0/0`) and SW3 (`G0/1`):**
   * **Check Root Cost:** Both SW2 and SW3 have a Root Cost of `4` (Tie!)[cite: 41].
   * **Check Bridge ID:** SW2 (`32769.B.B.B`) is lower than SW3 (`32769.C.C.C`)[cite: 41].
   * **Result:** **SW2 `G0/0` becomes Designated (`D` — Forwarding)**, and **SW3 `G0/1` becomes Non-Designated (Blocking)**—preventing any Layer 2 loop[cite: 41].

---

## 5. How to Manually Configure a Root Bridge (Cisco IOS)

In real networks, you should manually configure your core switch as the Root Bridge instead of leaving it to chance:

### Method 1: Using Macro Commands (Easiest)
```cisco
enable
configure terminal

! Force this switch to become the Primary Root Bridge for VLAN 1
spanning-tree vlan 1 root primary

! (Optional) Configure a backup switch as the Secondary Root Bridge
spanning-tree vlan 1 root secondary
end
write memory
```
*(Note: `root primary` automatically lowers the switch's priority to `24576`—or `4096` below the current root's priority—so it wins the election.)*

### Method 2: Setting Priority Manually (Multiples of 4096)
```cisco
enable
configure terminal
spanning-tree vlan 1 priority 4096
end
write memory
```

### Verification Commands
```cisco
show spanning-tree
show spanning-tree vlan 1
```
Look for the line **`This bridge is the root`** under the `Root ID` section and verify each interface's **Role** (`Root`, `Desg`, `Altn`) and **Sts** (`FWD`, `BLK`).