# Lab Network Build & Troubleshooting Notes

## Architecture Overview
To allow Kali (`192.168.56.10`) and Windows (`192.168.56.102`) to download updates and Nessus plugins while maintaining an isolated, static Host-Only scanning network, both VMs use a **Dual-NIC** setup:
* **Adapter 1 (NAT):** Handles external internet access via DHCP (`10.0.2.0/24`). Only Adapter 1 holds a Default Gateway and DNS servers.
* **Adapter 2 (Host-Only):** Handles internal lab traffic (`192.168.56.0/24`) using static IPs with **no Default Gateway** so external routing is never hijacked.
* **Metasploitable 2 (`192.168.56.101`):** Single-homed on **Host-Only only** (no internet access).

---

## VM Network Configuration Reference

### 1. Kali Linux (`192.168.56.10`)
* **NIC 1 (`eth0` — NAT):** Automatic DHCP (`Wired connection 1`).
* **NIC 2 (`eth1` — Host-Only):** Static IP `192.168.56.10/24` with blank gateway and DNS:
  ```bash
  sudo nmcli con mod "Wired connection 2" ipv4.addresses 192.168.56.10/24
  sudo nmcli con mod "Wired connection 2" ipv4.gateway ""
  sudo nmcli con mod "Wired connection 2" ipv4.dns ""
  sudo nmcli con mod "Wired connection 2" ipv4.method manual
  sudo nmcli con up "Wired connection 2"
  ```

### 2. Windows Target (`192.168.56.102`)
* **NIC 1 (`Ethernet` — NAT):** Automatic DHCP (`10.0.2.15/24`).
* **NIC 2 (`Ethernet 2` — Host-Only):**
  1. Ensure **Cable Connected** is checked in VirtualBox Adapter 2 Advanced settings (prevents `169.254.x.x` APIPA fallback).
  2. Disable APIPA auto-configuration, assign static IP without gateway, and allow ICMP echo requests for scanner discovery:
     ```powershell
     netsh interface ipv4 set global dhcpmediasense=disabled
     netsh interface ip set address name="Ethernet 2" static 192.168.56.102 255.255.255.0
     Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
     ```

### 3. Metasploitable 2 (`192.168.56.101`)
* **NIC 1 (`eth0` — Host-Only):** Configured in `/etc/network/interfaces` as static `192.168.56.101` (`255.255.255.0`) with no gateway.

---

## Connectivity Verification Checklist
- [x] Kali reaches external internet (`ping -c 3 8.8.8.8` & DNS resolution).
- [x] Windows reaches external internet (`ping 8.8.8.8`).
- [x] Kali reaches Windows on Host-Only (`ping -c 3 192.168.56.102`).
- [x] Kali reaches Metasploitable on Host-Only (`ping -c 3 192.168.56.101`).
- [x] Metasploitable has zero external internet access.
