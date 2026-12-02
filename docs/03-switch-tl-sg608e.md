# 🔀 Switch — TP-Link TL-SG608E (802.1Q VLANs)

> **Technical runbook.** This file is the condensed, reproducible *how-to*.
> The *why* (choices, trade-offs, lessons learned) lives in the journal: [Journal.md → Switch](Journal.md#-switch-et-vlan) (in French).

|                |                                                                                             |
| -------------- | ------------------------------------------------------------------------------------------- |
| **Hardware**   | TP-Link TL-SG608E, hardware version **V6** (label `UN/6.0`) — 8 × Gigabit, Easy Smart range |
| **Firmware**   | `1.0.0 Build 20221015 Rel.57595` (factory, no newer release published at time of setup)     |
| **Upstream**   | OPNsense 26.7.6, trunk on onboard Intel port `em0` (Router-on-a-Stick)                      |
| **Management** | Web UI, **HTTP only**, user `admin` (not changeable)                                        |

**Legend:** ✅ Done · 🕓 Planned

| # | Procedure | Status |
|---|---|---|
| 1 | [Target design](#1-target-design) | ✅ |
| 2 | [OPNsense prerequisites](#2-opnsense-prerequisites) | ✅ |
| 3 | [First login (offline)](#3-first-login-offline) | ✅ |
| 4 | [Management IP](#4-management-ip) | ✅ |
| 5 | [802.1Q VLANs & PVIDs](#5-8021q-vlans--pvids) | ✅ |
| 6 | [Management-plane test](#6-management-plane-test) | ✅ |
| 7 | [Integration & tests](#7-integration--tests) | ✅ |
| 8 | [Remove VLAN 1 (blackhole + unused ports)](#8-remove-vlan-1-blackhole--unused-ports) | ✅ |
| 9 | [Backups](#9-backups) | ✅ |
| 10 | [Ports 2 and 3 validation (Proxmox, Archer C7)](#10-ports-2-and-3-validation) | 🕓 |

---

## 1. Target design

**Golden rule:** at every step, at least one working admin path must exist. Test the new path **before** removing the old one, and always manage the switch **from a port you are not modifying**.

### 1.1 VLANs

| VLAN | Name (switch = OPNsense) | Subnet | Gateway |
|---|---|---|---|
| 10 | MANAGEMENT | `10.0.10.0/24` | `10.0.10.1` |
| 20 | USERS | `10.0.20.0/24` | `10.0.20.1` |
| 30 | IOT | `10.0.30.0/24` | `10.0.30.1` |
| 40 | GUEST | `10.0.40.0/24` | `10.0.40.1` |
| 50 | SERVICES | `10.0.50.0/24` | `10.0.50.1` |
| 60 | LAB | `10.0.60.0/24` | `10.0.60.1` |
| 999 | BLACKHOLE | — | — (catches untagged frames on the trunk) |

### 1.2 Port map (final state)

| Port | Connected to | Mode | Untagged | Tagged | PVID | State |
|---|---|---|---|---|---|---|
| 1 | OPNsense `em0` | Trunk | 999 | 10, 20, 30, 40, 50, 60 | **999** | Enabled |
| 2 | Proxmox host | Trunk | 10 | 50, 60 | 10 | Enabled |
| 3 | Archer C7 AP | Trunk | 10 | 20, 30, 40 | 10 | Enabled |
| 4 | Wired desktop | Access | 20 | — | 20 | Enabled |
| 5 | **Admin rescue port** | Access | 10 | — | 10 | Enabled |
| 6 | Physical lab | Access | 60 | — | 60 | Enabled |
| 7-8 | Unused | — | 1 (isolated) | — | 1 | **Disabled** |

### 1.3 Addresses

| Host | Address |
|---|---|
| OPNsense (MANAGEMENT) | `10.0.10.1` — single admin address |
| Switch | `10.0.10.2/24`, gateway `10.0.10.1`, static |
| Admin laptop (USB-C hub NIC) | `10.0.20.50` — DHCP reservation |
| OPNsense legacy LAN (rescue) | `192.168.10.1/24`, untagged on `em0`, unreachable through the switch |

---

## 2. OPNsense prerequisites

> Take a snapshot (`pre-switch`) + an encrypted config export first.

### 2.1 Web GUI listen interfaces — *System → Settings → Administration*

| Setting | Value |
|---|---|
| Listen interfaces | **LAN + MANAGEMENT** (not USERS) |

> This setting selects the **addresses** the GUI answers on, not where traffic may come from. Access control is done by firewall rules.

### 2.2 Aliases — *Firewall → Aliases*

| Name | Type | Content |
|---|---|---|
| `poste_admin` | Host(s) | `10.0.20.50` |
| `switch_mgmt` | Host(s) | `10.0.10.2` |

### 2.3 Admin rules — *Firewall → Rules*

All rules: **Pass**, direction **in**, IPv4, TCP, **Log** checked.

| Interface (rule) | Source | Destination | Dest. port | Description |
|---|---|---|---|---|
| MANAGEMENT | MANAGEMENT net | MANAGEMENT address | 443 | Admin OPNsense from VLAN 10 (rescue port 5) |
| USERS | `poste_admin` | MANAGEMENT address | 443 | Admin OPNsense from admin laptop |
| USERS | `poste_admin` | `switch_mgmt` | 80 | Admin switch from admin laptop |

> ⚠️ OPNsense 26.7: set **Interface (rule)** explicitly. Left empty (`any`), the rule becomes a **floating rule** applied to every interface. Leave **Interface (origin)** on `any`.

> Use *MANAGEMENT address* (`10.0.10.1` only), not *This Firewall* (all firewall addresses, including `10.0.20.1`).

### 2.4 Admin laptop DHCP reservation — *Services → Dnsmasq DNS & DHCP → Hosts*

| Field | Value |
|---|---|
| Host | `admin-hub` |
| IP addresses | `10.0.20.50` |
| Hardware addresses | `aa:bb:cc:dd:ee:ff` — **colon format, lowercase** |

> ⚠️ Do **not** paste the MAC as shown by Windows `ipconfig` (`AA-BB-CC-DD-EE-FF`). With dashes, the reservation is silently ignored and the client gets a dynamic address.

---

## 3. First login (offline)

Switch powered on, connected **only** to the admin PC, on **port 8** (left untouched until step 8).

1. No DHCP server → after 1–2 min the switch falls back to `192.168.0.1/24`.
2. Admin PC NIC: static `192.168.0.10/24`, no gateway, no DNS.
3. Browse to `http://192.168.0.1` (no HTTPS on this model).
4. Set the password (username `admin` cannot be changed). Store it in a password manager.
5. *System → System Info*: note hardware and firmware versions.

<!-- 📸 Image idea: System Info page (blur the MAC address) -->

---

## 4. Management IP

*System → IP Setting*

| Field | Value |
|---|---|
| DHCP Setting | **Disable** |
| IP Address | `10.0.10.2` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `10.0.10.1` |

After **Apply** the page stops responding (expected). Set the PC to `10.0.10.200/24` (outside every range of the addressing plan), no gateway, then browse to `http://10.0.10.2`.

> Why static: in DHCP mode the switch gets its address in whichever VLAN its request reaches, so the address can change with active ports.

---

## 5. 802.1Q VLANs & PVIDs

> ⚠️ Order matters: **create VLANs → set PVIDs → remove ports from VLAN 1.** Removing a port from the VLAN that is still its PVID may be refused.

### 5.1 Enable 802.1Q — *VLAN → 802.1Q VLAN*

*802.1Q VLAN Configuration* → **Enable** → Apply. All ports stay in VLAN 1 (no loss of access).

### 5.2 Create VLANs — same page, one **Add/Modify** per VLAN

`T` = Tagged · `U` = Untagged · `–` = Not Member

| VLAN | Name | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 |
|---|---|---|---|---|---|---|---|---|---|
| 10 | MANAGEMENT | T | U | U | – | U | – | – | – |
| 20 | USERS | T | – | T | U | – | – | – | – |
| 30 | IOT | T | – | T | – | – | – | – | – |
| 40 | GUEST | T | – | T | – | – | – | – | – |
| 50 | SERVICES | T | T | – | – | – | – | – | – |
| 60 | LAB | T | T | – | – | – | U | – | – |

### 5.3 PVIDs — *VLAN → 802.1Q PVID Setting*

| Port | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| PVID | 1 *(→ 999 in step 8)* | 10 | 10 | 20 | 10 | 60 | 1 | 1 |

> An access port needs **both** `U` in its VLAN (egress) **and** the matching PVID (ingress). One without the other = one-way traffic.

### 5.4 Edit VLAN 1

| Port | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| VLAN 1 | **U** (temporary bridge to legacy LAN) | – | – | – | – | – | U | U |

### 5.5 Backup

*System → System Tools → Backup and Restore* → **Backup Config**. Store outside the Git repository.

<!-- 📸 Image idea: 802.1Q VLAN summary table + PVID page -->

---

## 6. Management-plane test

Checks which VLANs the switch management IP answers on. Run while the switch is still offline.

PC static `10.0.10.200/24`. For each port below — **elevated** PowerShell:

```powershell
arp -d *                    # flush ARP cache (forces a fresh "who has 10.0.10.2?")
ping -n 4 10.0.10.2
# then open http://10.0.10.2 in a browser
```

| Port | Ingress VLAN | Expected if management were confined | Measured |
|---|---|---|---|
| 8 | 1 | Answers | ✅ Answers |
| 5 | 10 | Answers | ✅ Answers |
| 4 | 20 | No answer | ⚠️ **Answers** |
| 6 | 60 | No answer | ⚠️ **Answers** |

**Result:** the management interface answers on **every VLAN** (Easy Smart limitation, no setting to change it). Inter-VLAN isolation between hosts is not affected; only the switch admin page is exposed to a host that sets itself a `10.0.10.x` address. Accepted and mitigated — see [Appendix C](#appendix-c--known-limitations).

---

## 7. Integration & tests

**Cabling:** OPNsense `em0` → switch **port 1**. Admin PC back to **DHCP**.

After each port change:

```powershell
ipconfig /release
ipconfig /renew
ipconfig                    # check the address received
```

| Test | Port | Expected address | Must work | Must fail |
|---|---|---|---|---|
| A | 7 (VLAN 1 bridge) | `192.168.10.1xx` | `https://192.168.10.1`, Internet | — |
| B | 5 (MANAGEMENT) | `10.0.10.1xx`, gw `10.0.10.1` | `https://10.0.10.1`, `http://10.0.10.2` | `https://192.168.10.1` |
| C | 4 (USERS) | **`10.0.20.50`**, gw `10.0.20.1` | `https://10.0.10.1`, `http://10.0.10.2` | `https://10.0.20.1` |
| D | — | — | *Firewall → Log Files → Live View*: green entries labelled with the admin rules | — |

> No Internet / DNS on ports 4 and 5 is **expected** at this stage: only admin flows are allowed. The full flow matrix is in the firewall runbook.

---

## 8. Remove VLAN 1 (blackhole + unused ports)

> Work from **port 5** (`http://10.0.10.2`). Back up the switch config first.

1. *VLAN → 802.1Q VLAN*: create VLAN **999** `BLACKHOLE` — **port 1 Untagged**, all other ports Not Member.
2. *VLAN → 802.1Q PVID Setting*: port 1 → **999**.
3. *VLAN → 802.1Q VLAN*: edit VLAN 1 — port 1 **Not Member**, ports 7-8 **Untagged**, ports 2-6 Not Member.
4. Check immediately: `http://10.0.10.2` and `https://10.0.10.1` still load from port 5.
5. *Switching → Port Setting*: ports 7 and 8 → Status **Disable** → Apply.

> ⚠️ Keep VLAN 999 **single-member**. Adding ports 7/8 to it would bridge them to the untagged legacy LAN (`192.168.10.1`) and its "LAN to any" rule.

**Expected 802.1Q summary:**

| VLAN ID | Name | Member ports | Tagged | Untagged |
|---|---|---|---|---|
| 1 | Default | 7-8 | | 7-8 |
| 10 | MANAGEMENT | 1-3,5 | 1 | 2-3,5 |
| 20 | USERS | 1,3-4 | 1,3 | 4 |
| 30 | IOT | 1,3 | 1,3 | |
| 40 | GUEST | 1,3 | 1,3 | |
| 50 | SERVICES | 1-2 | 1-2 | |
| 60 | LAB | 1-2,6 | 1-2 | 6 |
| 999 | BLACKHOLE | 1 | | 1 |

**Final tests:**

| Port | Expected |
|---|---|
| 5 | `10.0.10.1xx`, OPNsense + switch reachable |
| 4 | `10.0.20.50`, OPNsense + switch reachable, `10.0.20.1` refused |
| 7 | Link LED off, no address |

---

## 9. Backups

| Backup | When |
|---|---|
| OPNsense snapshot `pre-switch` + encrypted export | Before step 2 |
| Switch config | After step 5, before and after step 8 |
| OPNsense snapshot `switch-ok` + encrypted export | After final tests |

Store all config files **outside the Git repository**.

---

## 10. Ports 2 and 3 validation

🕓 *To be completed with the Proxmox and Wi-Fi chapters:*

- [ ] Proxmox host gets its VLAN 10 address untagged on port 2; VMs on VLAN 50/60 (tagged) get `10.0.50.x` / `10.0.60.x`
- [ ] Archer C7 management untagged on VLAN 10 (`10.0.10.3`); SSIDs mapped to tagged VLANs 20/30/40

---

## Appendix A — Diagnostic commands

| Where | Command / page | Use |
|---|---|---|
| Windows | `ipconfig /release` then `ipconfig /renew` | Force a new DHCP lease after changing port |
| Windows | `ipconfig /all` | Adapter description + physical (MAC) address |
| Windows (admin) | `arp -d *` | Flush ARP cache before a reachability test |
| Windows | `ping -n 4 10.0.10.2` | Switch reachability |
| Switch | *System → System Info* | IP, gateway, firmware, hardware version |
| Switch | *VLAN → 802.1Q VLAN* (bottom table) | Membership summary per VLAN |
| Switch | *VLAN → 802.1Q PVID Setting* | PVID per port |
| OPNsense | *Services → Dnsmasq DNS & DHCP → Leases* | MAC actually seen by the DHCP server |
| OPNsense | *Firewall → Log Files → Live View* (filter on an IP) | Green = passed, red = blocked, *Label* = rule |

## Appendix B — Troubleshooting

| Symptom | Check | Fix |
|---|---|---|
| Switch page lost after changing its IP | PC still in the old subnet | Set PC to `10.0.10.200/24`, browse to the new IP |
| Switch unreachable at `192.168.0.1` right after power-on | DHCP timeout not reached yet | Wait 1–2 min |
| Access port works one way only | `U` membership and PVID | Port must be `U` in its VLAN **and** have that VLAN as PVID |
| Admin laptop gets `10.0.20.1xx` instead of `10.0.20.50` | MAC format in *Hosts*; MAC in *Leases* | Re-enter MAC as `aa:bb:cc:dd:ee:ff`, delete the old lease, renew |
| Admin rule matches on unexpected interfaces | Rule listed under *Floating rules* | Set *Interface (rule)* to MANAGEMENT / USERS |
| `https://10.0.20.1` loads | Listen interfaces include USERS | Remove USERS from *Listen interfaces* |
| Port 7/8: no link | — | Expected: ports disabled. Enable + assign a VLAN to use them |
| Locked out of everything | — | Rescue port 5; or unplug trunk and connect a PC directly to `em0` (legacy LAN `192.168.10.1`); or OPNsense console |

## Appendix C — Known limitations

| Limitation | Impact | Mitigation |
|---|---|---|
| Management VLAN not configurable | Admin page answers on every VLAN ([§6](#6-management-plane-test)) | Strong unique password, config backup; upgrade path: switch with management VLAN |
| HTTP only | Password sent in clear text | Manage only over wired links (port 5 or admin laptop) |
| Username `admin` fixed | Half of the credentials is known | Long unique password |
| Firmware updates | None published for V6 at setup time | Check the TP-Link support page (select **V6**) periodically |

## Appendix D — References

- [TP-Link — TL-SG605E / TL-SG608E installation guide](https://www.tp-link.com/us/document/111307/)
- [TP-Link — TL-SG608E downloads (V6)](https://www.tp-link.com/us/support/download/tl-sg608e/v6)
- [TP-Link community — Management VLAN on TL-SG608E](https://community.tp-link.com/en/home/forum/topic/653248)
- [TP-Link community — TL-SG608E firmware upgrade](https://community.tp-link.com/en/home/forum/topic/712566)
- [OPNsense documentation — Firewall rules](https://docs.opnsense.org/manual/firewall.html)
