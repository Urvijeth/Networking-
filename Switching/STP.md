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