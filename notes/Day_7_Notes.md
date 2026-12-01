# Day 7 — Repo Setup, Static IPs for All Three VMs, Scanner Readiness

## Goal for the day
1. Create the public portfolio repo and seed it with Days 1–6 notes.
2. Convert Metasploitable 2, Kali, and the Windows VM from DHCP to static IPs on the host-only network.
3. Verify every VM can reach every other VM, and that Windows → Kali Splunk forwarding still works after the IP change.
4. Write the 5-IP budget for Nessus Essentials (used from Day 9 onward).

---

## 1. Repo setup

1. **New public repo:** `vm-detection-lab`
   → https://github.com/ankitaaKJ/vm-detection-lab/tree/main
2. **Folder structure:**
   ```
   /lab
   /vm-scanning
   /spl
   /detections
   /case-study
   /cloud
   /notes
   ```
3. **README** should cover: lab network diagram, VM list, and tool versions — this is the first thing anyone reviewing the repo (including a hiring manager) will read.
4. **Never commit:** license keys, passwords, or any IP you don't want public. (Static IPs on a private `192.168.56.0/24` host-only network are fine to publish — they're not reachable from outside your machine. Qualys/Nessus activation codes, API keys, and AWS account IDs are the things to actually keep out.)
5. **In `/notes`:** copy the daily note template from the Notes System tab and backfill short notes for Days 1–6 from your existing screenshots.

> Separately: Splunk-specific lesson notes (the "Using Fields" series) already live in a dedicated `splunk-learning` repo rather than this one — keep lab/VM notes and Splunk-course notes in their own repos so each stays easy to navigate.

---

## 2. Static IP plan for the host-only network

Today's work fixes one IP per VM so nothing shifts on reboot. This matters specifically because **Nessus Essentials (from Day 9) counts unique hosts cumulatively across every scan** — a VM that changes address looks like a brand-new host and burns another slot of the 5-IP limit.

| VM | Role | Static IP | Set via |
|---|---|---|---|
| Metasploitable 2 | Scan target | `192.168.56.101` | edited `/etc/network/interfaces`, `inet static` |
| Windows 11 | Scan target / Sysmon source | `192.168.56.102` | PowerShell `New-NetIPAddress` |
| Kali | Scanner / Splunk indexer | `192.168.56.10` | `nmcli con mod ... ipv4.method manual` |

> **Updated:** Kali was first set to `.103` (shown in the original command/screenshot below), then later changed to `192.168.56.10` — closer to the `.100` convention this note already flagged for a dedicated Nessus/Splunk server rather than a scan target. The commands below are left as originally run for an accurate record; just substitute `192.168.56.10/24` for `192.168.56.103/24` if re-running them today.

This keeps Kali clearly outside the `.101`–`.102` scan-target range, with `.103` upward free for any additional targets.

### a) Metasploitable 2 → static

1. Checked current config: `/etc/network/interfaces` had `iface eth0 inet dhcp`.
2. Edited it with `nano` to:
   ```
   iface eth0 inet static
       address 192.168.56.101
       netmask 255.255.255.0
   ```
3. Applied it without a reboot:
   ```bash
   sudo /etc/init.d/networking restart
   ifconfig eth0
   ```
4. **Confirmed:** `eth0` came back up with `inet addr:192.168.56.101` — same IP it had under DHCP, now persistent.

### b) Kali → static

```bash
sudo nmcli con mod "Wired connection 1" ipv4.addresses 192.168.56.103/24 ipv4.method manual
sudo nmcli con down "Wired connection 1" && sudo nmcli con up "Wired connection 1"
```

**Verified:**
```bash
ip -4 addr show eth0
# inet 192.168.56.103/24 ... state UP

ping -c 3 192.168.56.101
# 3 packets transmitted, 3 received, 0% packet loss, rtt 2.17–3.68 ms
```

Kali → Metasploitable connectivity confirmed over the new static addresses.

### c) Windows → static

**Step 1 — host-only adapter in VirtualBox:**
VM Settings → Network → Adapter 1 → Attached to **Host-only Adapter** → Name **VirtualBox Host-Only Ethernet Adapter** (same adapter Kali and Metasploitable use). *(If the Windows VM still needs general internet access for updates, Adapter 2 can be added as NAT separately — host-only handles only the lab traffic.)*

**Step 2 — static IP, PowerShell (run as Administrator):**
```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
# Name: Ethernet   InterfaceDescription: Intel(R) PRO/1000 MT Desktop Adapter   Status: Up

New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.56.102 -PrefixLength 24
```
`-DefaultGateway` is deliberately omitted — there's no router on this network, so adding one would just cause misleading "no gateway reachable" noise.

**Confirmed output:** `IPAddress: 192.168.56.102`, `PrefixOrigin/SuffixOrigin: Manual`, `InterfaceAlias: Ethernet` — the static address took.

*(GUI alternative, if PowerShell isn't preferred: `ncpa.cpl` → right-click the host-only adapter → Properties → IPv4 → same address/mask, gateway left blank.)*

**Step 3 — verify connectivity and Splunk forwarding, from Windows PowerShell:**
```powershell
ipconfig                                   # confirms 192.168.56.102 is active
ping 192.168.56.101                        # → Metasploitable
ping 192.168.56.10                         # → Kali (now .10; was .103 at the time of this check)
Test-NetConnection -ComputerName 192.168.56.10 -Port 9997    # Splunk receiver port
```
- `TcpTestSucceeded : True` on the port-9997 check means Sysmon logs are still flowing to the Kali Splunk indexer after the IP change — this is the step that actually matters, since an IP change is exactly the kind of thing that silently breaks forwarding if the forwarder's config still points at an old address.
- **This now applies for real:** since Kali's IP changed again after this check (from `.103` to `192.168.56.10`), the Windows forwarder's config needs the same fix described below, or Sysmon logs silently stop arriving even though everything looks fine on the Windows side.

**Action needed now that Kali is `192.168.56.10`:**
1. On Windows, edit `C:\Program Files\SplunkUniversalForwarder\etc\system\local\outputs.conf`.
2. Update the `server =` line under `[tcpout:...]` to `server = 192.168.56.10:9997`.
3. Restart the **SplunkForwarder** service via `services.msc` (or `Restart-Service SplunkForwarder` in an admin PowerShell).
4. Re-run `Test-NetConnection -ComputerName 192.168.56.10 -Port 9997` and confirm `TcpTestSucceeded : True` before trusting any new Sysmon data.

---

## 3. Lab-notes privacy rules (HTB / CyberDefenders / BTLO)

Keep write-ups of Hack The Box, CyberDefenders, and Blue Team Labs Online challenges in a **private** folder or private repo, not in the public `vm-detection-lab` repo. HTB specifically restricts publishing solutions to *active* machines/challenges — retired content is generally fine to publish, active content isn't. Check each platform's current write-up policy before making anything public, since these rules can change and vary slightly per platform.

---

## 4. Scanner readiness (the 5-IP budget)

With all three VMs now static, the host-only network's addressable scan targets for the free-tier scanners are fixed:

```
# /lab/ip-plan.md
192.168.56.10   Kali               (scanner — do not scan)
192.168.56.101  Metasploitable 2   (target)
192.168.56.102  Windows 11         (target)
192.168.56.103+ reserved / spare
```

**Rules that follow from this, going into Day 9 (Nessus activation):**
- Never target the scanner VM (Kali) or the physical host itself — only the two intentional targets.
- A changed IP on any target counts as a new unique host against Nessus Essentials' 5-host cumulative limit, which is exactly why this was worth locking down *before* activating Nessus, not after.

---

## Key takeaway

By the end of Day 7: the portfolio repo exists with a clear structure, and the entire lab network is static and documented (`.10` Kali, `.101` Metasploitable, `.102` Windows — Kali's address was updated from `.103` to `.10` after the initial setup). Windows-to-Kali Splunk forwarding was explicitly verified once already; because Kali's IP has since changed again, that same `outputs.conf` fix now needs to be applied for real before trusting any new logs. The fixed IP plan is also now a hard prerequisite satisfied for Day 9, where Nessus Essentials' 5-host limit starts counting against whatever IPs are in use.
