# Host-Only Network & Scanner IP Plan

* **Hypervisor Network:** VirtualBox Host-Only Ethernet Adapter
* **Subnet CIDR:** `192.168.56.0/24`
* **Subnet Mask:** `255.255.255.0`
* **Default Gateway:** None (Isolated Host-Only subnet; internet handled via secondary NAT NICs on Kali & Windows)
* **Nessus Essentials IP Budget:** **5 Unique Target IPs Max** (2 active, 3 reserved)

---

## Static IP Allocation Table

| IP Address | Hostname / VM | OS / Role | NIC Configuration | Nessus Target? | Budget Slot |
| :--- | :--- | :--- | :--- | :---: | :---: |
| `192.168.56.1` | Host OS Adapter | Hypervisor Host | Host-Only Virtual Adapter | **NO (NEVER)** | — |
| `192.168.56.10` | `kali-scanner` | Kali Linux (Nessus Scanner / Attack Box) | NIC 1: NAT<br>NIC 2: Host-Only (Static) | **NO (NEVER)** | — |
| `192.168.56.101` | `metasploitable` | Metasploitable 2 (Vulnerable Linux Target) | NIC 1: Host-Only (Static)<br>NIC 2: *Disabled* | **YES** | **Slot 1 / 5** |
| `192.168.56.102` | `win-target` | Windows Endpoint Target | NIC 1: NAT<br>NIC 2: Host-Only (Static) | **YES** | **Slot 2 / 5** |
| `192.168.56.103` | *Reserved* | Future Target VM | Host-Only (Static) | *Optional* | **Slot 3 / 5** |
| `192.168.56.104` | *Reserved* | Future Target VM | Host-Only (Static) | *Optional* | **Slot 4 / 5** |
| `192.168.56.105` | *Reserved* | Future Target VM | Host-Only (Static) | *Optional* | **Slot 5 / 5** |

---

## Scanner Operational Rules

1. **Cumulative License Tracking:** Nessus Essentials counts every unique scanned IP cumulatively across scan history. Static IPs are strictly enforced on all target VMs to prevent DHCP lease renewals from consuming extra slots.
2. **Explicit Target Lists Only:** Enter **only** `192.168.56.101, 192.168.56.102` in Nessus scan target fields. **Never** scan CIDR blocks (e.g., `192.168.56.0/24`) or IP ranges.
3. **Strict Exclusions:** Never target the hypervisor host (`192.168.56.1`) or the scanner VM itself (`192.168.56.10`).
4. **Target Isolation:** `metasploitable` (`192.168.56.101`) must remain strictly single-homed on the Host-Only adapter with no NAT or internet access.
