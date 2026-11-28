# Default Routing

## 1. What is Default Routing?

**Default routing** is a special type of static route used when a router does not have a specific entry in its routing table for a destination network. It acts as the **Gateway of Last Resort** and matches **any** unknown IP address using `0.0.0.0 0.0.0.0` (`0.0.0.0/0`).

### Key Characteristics
* **Special Static Route:** Configured manually using `0.0.0.0/0` (matches all networks).
* **Administrative Distance (AD):** `1` (same as a standard static route).
* **Routing Table Symbol:** Shown as **`S*`** (`S` = Static, `*` = Candidate Default).
* **Efficiency:** Keeps routing tables small by replacing dozens of individual static routes with a single catch-all entry.

---

## 2. Common Use Cases

* **Edge Router to ISP (Internet Access):** An enterprise edge router cannot store every network on the internet, so it uses a default route pointing to the ISP router.
* **Stub Networks:** A branch or end router with only one exit path (for example, **R1** pointing everything to **R2**, or **R6** pointing everything to **R5** in the 6-router lab) only needs one default route instead of multiple static routes.
* **Small Office / Home Networks:** Simplifies configuration where all non-local traffic leaves through a single gateway.

---

## 3. Cisco IOS Configuration & Verification

### Syntax
```cisco
ip route 0.0.0.0 0.0.0.0 <next-hop-ip>
```

### Example (on R1 pointing to R2)
```cisco
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.1.2
end
write memory
```

### Verification
```cisco
show ip route
```
Look for:
```text
Gateway of last resort is 10.0.1.2 to network 0.0.0.0
S*   0.0.0.0/0 [1/0] via 10.0.1.2
```
![Static Routing Topology](../images/static.jpg)
