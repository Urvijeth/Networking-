# VTP (VLAN Trunking Protocol)

## 1. What is VTP?

**VTP (VLAN Trunking Protocol)** is a **Cisco proprietary protocol** that allows you to create, modify, and delete VLANs on a central **VTP server** switch, and have other switches (**VTP clients**) automatically synchronize their VLAN database to match it.

* **Purpose:** Designed for large networks with many VLANs so network engineers do not have to manually configure every VLAN on every switch.
* **How Advertisements Travel:** VTP messages are sent over **802.1Q trunk ports** (using the native VLAN, VLAN 1 by default).
* **Versions:** There are three VTP versions: **1**, **2**, and **3**.
* **Best Practice Recommendation:** VTP is **rarely used** in modern networks, and Cisco best practice recommends **not using it** (set switches to `transparent` or `off`) because a single mistake can wipe out VLANs across the entire network.

---

## 2. VTP Modes

Cisco switches operate in **VTP Server mode by default**. There are three main VTP modes:

| VTP Mode | Create / Modify / Delete VLANs? | Syncs VLAN Database? | Forwards VTP Advertisements? | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Server** *(Default)* | **Yes** | **Yes** | **Yes** | Advertises its VLAN database to other switches and updates if it sees a higher revision number. |
| **Client** | **No** | **Yes** | **Yes** | Cannot add, edit, or delete VLANs locally; relies completely on VTP servers for VLAN updates. |
| **Transparent** | **Yes** *(Local only)* | **No** | **Yes** *(Same domain)* | Maintains its own local VLAN database in NVRAM; ignores VTP updates for itself but passes them along to other switches. |

*(Note: VTP version 3 also adds an **`off`** mode, which disables VTP completely and does not even forward advertisements.)*

---

## 3. How VTP Synchronization Works

VTP relies on two key values to decide whether switches should share VLAN information:

1. **VTP Domain Name:**
   * Switches must be in the **same VTP domain** to synchronize VLANs.
   * By default, a switch has no domain name (`NULL`). If a switch with a `NULL` domain receives a VTP advertisement containing a domain name (for example, `cisco`), it **automatically joins** that VTP domain.

2. **Configuration Revision Number:**
   * Starts at `0` and **increases by 1** every time a VLAN is added, modified, or deleted on a VTP server.
   * When a switch (in Server or Client mode) receives a VTP advertisement in the **same VTP domain** with a **higher revision number**, it overwrites its own VLAN database to match the new advertisement.

---

## 4. The Major Danger of VTP

Because VTP blindly trusts whichever switch has the **highest configuration revision number**, connecting an unverified switch can take down an entire network:

* **The Scenario:** Suppose you take an old lab switch that has the **same VTP domain name** and a **higher revision number** (e.g., `Revision 15`, with only default VLAN 1) and plug it into a production network (at `Revision 10`, with 50 active VLANs).
* **The Result:** Every switch in the production network sees `Revision 15 > Revision 10`, overwrites its VLAN database, and **deletes all 50 VLANs**—disconnecting all users immediately.

> **How to Reset a Switch's Revision Number to `0`:** Change its VTP mode to `transparent` (or change the VTP domain name to a temporary dummy name and back) before connecting it to a network.

---

## 5. Cisco IOS Configuration & Verification

### Recommended Safe Configuration (Disable VTP Sync)
```cisco
enable
configure terminal
vtp mode transparent
end
write memory
```

### Lab Example: Configuring a VTP Server & Client
**On VTP Server (SW1):**
```cisco
enable
configure terminal
vtp mode server
vtp domain cisco
vtp password cisco123
vtp version 2

vlan 10
 name ENG
vlan 20
 name HR
end
write memory
```

**On VTP Client (SW2):**
```cisco
enable
configure terminal
vtp mode client
vtp domain cisco
vtp password cisco123
vtp version 2
end
write memory
```

### Verification Commands
```cisco
show vtp status
show vtp password
show vlan brief
```
*(In `show vtp status`, check **VTP Operating Mode**, **VTP Domain Name**, **Number of existing VLANs**, and **Configuration Revision**.)*