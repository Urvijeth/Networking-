# DTP (Dynamic Trunking Protocol)

## 1. What is DTP?

**DTP (Dynamic Trunking Protocol)** is a **Cisco proprietary protocol** that allows Cisco switches to automatically negotiate with a connected neighbor switch to decide whether the link between them should become an **access port** or a **trunk port**—without manual configuration.

* **Vendor Specific:** Works only on Cisco switches (other vendors do not support DTP).
* **Enabled by Default:** DTP is turned on by default on all Cisco switch interfaces.
* **Purpose:** Automatically forms a trunk link when two switches are connected together.

---

## 2. DTP Port Modes

A switchport can operate in four administrative modes:

| Mode | Behavior | Default On |
| :--- | :--- | :--- |
| **`dynamic desirable`** | Actively sends DTP messages asking the other switch to form a trunk. | Older Cisco switches |
| **`dynamic auto`** | Passively waits—becomes a trunk **only if** the neighbor actively asks (`desirable` or `trunk`). | Newer Cisco switches |
| **`trunk` (On)** | Forces the port to be a permanent trunk and sends DTP frames unless disabled. | Manual configuration |
| **`access` (Off)** | Forces the port to be a permanent access port and **disables DTP** on that interface. | Manual configuration |

---

## 3. How Two Switches Interact (DTP Negotiation)

When you plug **Switch 1** into **Switch 2**, the resulting link depends on the DTP mode configured on both ends:

| Switch 1 Mode | Switch 2 Mode | Resulting Link | Why? |
| :--- | :--- | :--- | :--- |
| `dynamic auto` | `dynamic auto` | **Access** | Both sides wait passively; neither initiates trunking. |
| `dynamic auto` | `dynamic desirable` | **Trunk** | Switch 2 actively initiates; Switch 1 agrees. |
| `dynamic desirable` | `dynamic desirable` | **Trunk** | Both sides actively negotiate a trunk. |
| `trunk` | `dynamic auto` | **Trunk** | Switch 1 forces trunking and sends DTP; Switch 2 agrees. |
| `trunk` | `dynamic desirable` | **Trunk** | Both sides want a trunk. |
| `trunk` | `trunk` | **Trunk** | Both sides are manually set to trunk. |
| `access` | `dynamic auto` / `desirable` | **Access** | Access mode disables DTP, so the neighbor stays in access mode. |
| `trunk` | `access` | **Broken / Mismatch** | One side tags frames (`802.1Q`) while the other expects untagged frames. |

> **Beginner Takeaway:** On **newer Cisco switches**, all ports default to **`dynamic auto`**. If you connect two new switches together without configuring anything, **`auto` + `auto` = Access** (no trunk is formed automatically).

---

## 4. Security Best Practices & Disabling DTP

In real-world networks, relying on DTP is a **security risk**. If an attacker plugs a rogue switch or laptop running DTP tools into an open switchport set to `dynamic auto` or `desirable`, they can negotiate a trunk link and gain access to all VLANs (**VLAN Hopping attack**).

### Best Practice Rules
1. **Never rely on DTP**—always manually configure ports as either `access` or `trunk`.
2. **Disable DTP** on every switchport:
   * On **access ports**, running `switchport mode access` automatically disables DTP.
   * On **trunk ports**, manually set `switchport mode trunk` and add **`switchport nonegotiate`** to stop sending DTP frames.

---

## 5. Cisco IOS Configuration & Verification

### Recommended Access Port Configuration (PCs / End Devices)
```cisco
enable
configure terminal
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 10
end
write memory
```
*(Setting `switchport mode access` automatically turns off DTP negotiation.)*

### Recommended Trunk Port Configuration (Switch-to-Switch)
```cisco
enable
configure terminal
interface fastEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport nonegotiate
end
write memory
```
*(Note: On Layer 3 switches, run `switchport trunk encapsulation dot1q` before `switchport mode trunk`.)*

### Verification Commands
```cisco
show interfaces fastEthernet 0/1 switchport
show dtp interface fastEthernet 0/1
```
Look for:
* **`Administrative Mode: trunk`** (or `static access`)
* **`Negotiation of Trunking: Off`** (confirms DTP is disabled)