# Build log

Each step lists what was done, why, and how it was verified.

## 1. Firewall (FW-01)

- **Created FW-01** with two network adapters: VMnet8 (NAT) and the `CORP-LAN` LAN segment.
  - *Why:* a firewall must sit between two networks to filter traffic. A LAN segment was used for the inside network because VMware runs no DHCP server on LAN segments.
- **Installed OPNsense** (ZFS, stripe, single disk).
- **Assigned interfaces** by matching VMware MAC addresses: `em0` = WAN, `em1` = LAN.
  - *Verified:* console shows `LAN (em1) → 192.168.1.1/24` and `WAN (em0) → DHCP` from 192.168.54.0/24.
- **Kept defaults** for routing, outbound NAT and LAN DHCP.

## 2. Admin workstation (IT-01)

- **Created IT-01** (Windows 11 Pro) on `CORP-LAN` as the dedicated management machine.
- **Fixed a DNS failure:** Unbound's recursive mode failed behind three NAT layers; switched to forwarding (upstream 192.168.54.2). See [troubleshooting #1](../troubleshooting/troubleshooting.md#1-workstation-cant-resolve-names).

## 3. Firewall hardening

- **SSH enabled on the LAN interface only.** *Why:* management access must never be reachable from the WAN.
- **Root SSH login disabled** (OPNsense default, confirmed).
- **Named admin account `tlang.admin`** created on OPNsense for SSH. This is a local firewall account, separate from the AD account of the same name.
- **Current state:** password authentication enabled; key-based auth planned.

## 4. Domain controller (DC-01)

- **Created DC-01** (Server 2025, Desktop Experience) on `CORP-LAN`.
- **Static IP 192.168.1.2**, gateway and DNS 192.168.1.1.
  - *Why DNS pointed at FW-01 first:* nothing on DC-01 answers DNS before promotion, and it needed working DNS for activation and updates.
- **Installed AD DS** and **promoted** DC-01 to a new forest, `langlabs.internal`. The DNS Server role was added during promotion.
- **DNS client after promotion:** preferred 192.168.1.2 (itself), alternate 127.0.0.1.
- **DNS forwarder:** 192.168.1.1 (FW-01).
  - *Verified:* `nslookup langlabs.internal` → 192.168.1.2; `nslookup google.com` → non-authoritative answer.
- **RDP enabled** as a fallback; day-to-day management is done from IT-01.
- **Time zone set to Eastern; location services off.** *Why:* servers don't move, and logs should match local time.

## 5. Client DNS

- **DHCP option 6 on FW-01 → 192.168.1.2** (Services → Dnsmasq DNS & DHCP → DHCP Options, LAN).
  - *Why:* domain members need a DNS server that holds the AD SRV records.
- **Unbound domain override:** `langlabs.internal` → 192.168.1.2.
  - *Why:* anything still querying FW-01 can resolve the domain. Only the domain is forwarded, so there's no loop.

**Resolution path:**
```
Client → DC-01 ─┬─ langlabs.internal → answered by DC-01
                └─ everything else  → FW-01 → VMware NAT → internet
```

## 6. Active Directory setup

- **Joined IT-01** to `langlabs.internal`.
- **Installed RSAT** on IT-01: AD DS tools, DNS Server tools, Group Policy Management tools.
  - *Why:* AD is managed from the admin workstation, not by logging in to the DC.
- **Built the OU structure**, created admin and standard accounts and security groups. Details: [Active Directory](active-directory.md).
- **Redirected the default computer container** to `OU=Desktops`:
  ```
  redircmp "OU=Desktops,OU=Workstations,OU=LANGLABS,DC=langlabs,DC=internal"
  ```
  - *Why:* the built-in `Computers` container isn't an OU and can't receive GPOs.
  - *Verified:* `Get-ADDomain | Select-Object ComputersContainer` returns the new OU. (Required an elevated prompt — see [troubleshooting #2](../troubleshooting/troubleshooting.md#2-redircmp-fails-for-a-domain-admin).)
- **Created a reverse lookup zone** `1.168.192.in-addr.arpa` (AD-integrated, secure dynamic updates only).
  - *Why:* resolves IPs to names for logs and troubleshooting; secure updates mean only authenticated domain members can register records.
  - *Verified:* `ipconfig /registerdns` created PTR records; `nslookup` now identifies the server as `DC-01.langlabs.internal`.

## 7. Group Policy

- **Created GPO `Admin Workstations - Logon Restrictions`**, linked to `Workstations/Admin`.
- **Setting:** Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → User Rights Assignment → **Allow log on locally = Administrators**.
  - *Why:* by default, workstations grant this right to the built-in Users group, which contains Domain Users, so any domain user could sign in to the admin workstation. On domain-joined machines the local Administrators group includes Domain Admins, so admin access is kept.
  - *Why Allow instead of Deny:* Deny log on locally overrides Allow, so a Deny-based rule risks locking out admins who end up in a denied group.
  - *Why linked at `Admin` and not `Workstations`:* the restriction should apply only to admin workstations, not to standard user desktops.
  - *Verified:* `gpupdate /force` then `gpresult /r /scope computer` lists the GPO; sign-in as `tlang` refused; `tlang.admin` still signs in.

### Password and lockout policy

- **Configured in the Default Domain Policy** (domain root).
  - *Why the domain root:* domain account policy is only applied from GPOs linked at the domain. Password settings linked to an OU affect local accounts only.

| Setting | Value | Reason |
|---|---|---|
| Minimum password length | 12 | Length is the main defense against guessing; above NIST's minimum of 8 |
| Maximum password age | Unlimited | Current NIST guidance: change only on evidence of compromise; forced rotation encourages predictable patterns |
| Enforce password history | 24 | Prevents cycling back to recent passwords on reset |
| Complexity | Enabled | Common in enterprise AD; paired with length rather than relied on alone |
| Lockout threshold | 10 attempts | Limits brute force and password spraying; NIST recommends no fewer than 10 |
| Lockout duration / reset counter | 15 / 15 minutes | Slows attacks without long user lockouts |

- *Verified:* `net accounts /domain` shows the values above. (Required `gpupdate /force` on DC-01 — see [troubleshooting #4](../troubleshooting/troubleshooting.md#4-domain-password-policy-not-applying).)
- *Known limitation:* AD's built-in policy can't block breached or common passwords.

### Logon banner

- **Created GPO `Domain - Logon Banner`**, linked at the domain root.
- **Settings:** Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options:
  - *Interactive logon: Message title:* "WARNING: This system is restricted to authorized users."
  - *Interactive logon: Message text:* "This system is for authorized LangLabs use only. Activity may be monitored and recorded. Unauthorized use is prohibited."
  - *Why the domain root:* the banner should appear on every machine, including DC-01, which sits in the built-in Domain Controllers OU outside `LANGLABS`.
  - *Why a separate GPO:* the Default Domain Policy is kept for account policies only, per Microsoft guidance. Recovery with `dcgpofix` would wipe anything else stored there, and a separate GPO can be unlinked on its own.
  - *Why Computer Configuration:* the banner appears before anyone signs in, so it's tied to the machine, not a user.
  - *Verified:* banner shown and acknowledged before sign-in on IT-01.

## 8. Firewall sign-in with AD (LDAPS)

- **Created a self-signed certificate on DC-01** for LDAPS (valid until 2031) and imported its public certificate into FW-01 under System → Trust → Authorities as `LangLabs - Root - CA`.
  - *Why:* LDAP over SSL (port 636) encrypts the bind and every query, so credentials never cross the network in clear text. Windows Server 2025 also requires LDAP signing by default, which plain LDAP from OPNsense doesn't do.
  - *Why the import:* FW-01 must trust the issuer of the DC's certificate, or the TLS handshake fails.
- **Created a dedicated bind account**, `ldaps.service`, used only by FW-01 to search the directory. Its password is stored in a password manager, not in this repo.
- **Added DC-01 as an LDAP server** (System → Access → Servers):

| Setting | Value | Reason |
|---|---|---|
| Hostname | `DC-01.langlabs.internal` | Must match the name on the DC's certificate; resolves through the Unbound domain override |
| Port / transport | 636 / SSL - Encrypted | LDAPS |
| Base DN | `DC=langlabs,DC=internal` | Domain root |
| Authentication container | `OU=Users,OU=LANGLABS,...` (entire subtree) | Covers Admins and Standard Users |
| Extended Query | `memberOf=CN=SG-Firewall-Admins,...` | Only members of this group can sign in |
| User naming attribute | `sAMAccountName` | Users sign in with their AD username |
| Synchronize groups / Limit groups | On / `SG-Firewall-Admins` | Maps the AD group to the matching OPNsense group; no other AD group can grant firewall rights |
| Automatic user creation | On | Creates the OPNsense user record on first sign-in |

- **Created a local OPNsense group `SG-Firewall-Admins`** with all pages, so the synced AD group grants full admin rights.
- **Kept Local Database enabled** alongside LDAP for web GUI sign-in, so the firewall stays reachable if DC-01 or its certificate fails.
  - *Verified:* `tlang.admin` (in `SG-Firewall-Admins`) signs in with AD credentials and receives admin rights.
  - *Known limitations:* plain `memberOf` matches direct members only (nested groups would need `memberOf:1.2.840.113556.1.4.1941:=`). Auto-created users stay on FW-01 after leaving the group; sign-in is blocked, but the local record must be deleted manually during offboarding. The self-signed certificate must be renewed manually before 2031.
  - See [troubleshooting #6](../troubleshooting/troubleshooting.md#6-dc-keeps-presenting-an-old-ldaps-certificate) for the stale certificate issue hit during setup.

## 9. Remote-access VPN (IPsec IKEv2 + NPS/RADIUS)

**Goal:** a remote laptop (LT-01, on the VMnet8 "internet") signs in to the VPN with its AD account; access limited to members of `SG-VPN-Users`.

**Login flow:** LT-01 → IKEv2 to FW-01 (`192.168.54.131`, UDP 500 then 4500 for NAT-T) → both sides agree on `aes256-sha256-modp2048` → FW-01 proves its identity with its certificate → user signs in with EAP-MSCHAPv2, relayed by FW-01 to NPS on DC-01 over RADIUS → NPS checks AD and the network policy → LT-01 receives an address from `192.168.2.0/24`.

### NPS on DC-01 (RADIUS)

- Installed the Network Policy and Access Services role and registered NPS in AD (`DC-01$` is a member of *RAS and IAS Servers*).
- Created security group `SG-VPN-Users`.
- **RADIUS client** `FW-01`, address `192.168.1.1` (the firewall interface facing DC-01, not the WAN address), generated shared secret (stored in a password manager), Message-Authenticator required.
- **Network policy** `VPN - IPSec Remote Access (SG-VPN-Users)`, processing order 1:
  - Conditions: Windows Groups = `SG-VPN-Users`, NAS Port Type = Virtual (VPN)
  - Constraints: EAP type **Microsoft: Secured password (EAP-MSCHAP v2)** only; all "less secure" methods unchecked
  - Ignore user account dial-in properties (access controlled by group membership only)
  - *Why:* least privilege. Office-only staff don't need remote access, and access is revoked by removing one group membership.

### FW-01: RADIUS server and certificates

- **System → Access → Servers:** `DC-01 (Radius)`, `192.168.1.2`, port 1812, protocol MSCHAPv2, same shared secret. Selected under **VPN → IPsec → Mobile & Advanced Settings → eap-radius**.
- **System → Trust:** internal CA `LangLabs VPN CA`, and server certificate `FW-01 IPsec` (type Server, RSA-2048/SHA256, 397 days, CN and IP SAN = `192.168.54.131`). The Server type adds the Server Authentication and IKE Intermediate EKUs Windows requires.

### FW-01: IPsec connection (VPN → IPsec → Connections)

| Setting | Value |
|---|---|
| Version / MOBIKE | IKEv2 / on |
| Proposals (IKE) | `aes256-sha256-modp2048` only (`default` removed) |
| Local addresses | `192.168.54.131` |
| Remote addresses | empty (road-warrior clients connect from any address) |
| Pool | `VPN-Pool` = `192.168.2.0/24`, DNS `192.168.1.2` |
| Local auth | Public Key, Id `192.168.54.131`, cert `FW-01 IPsec` |
| Remote auth | EAP RADIUS, EAP Id `%any` |
| Child | tunnel, local traffic selector `192.168.1.0/24` (split tunnel), ESP `aes256-sha256-modp2048`, rekey 0 (Windows client) |

- **Verified before testing** by reading the generated config at **Mobile & Advanced Settings → swanctl.conf** (see [troubleshooting #9](../troubleshooting/troubleshooting.md#9-ipsec-config-errors-caught-in-swanctlconf)).

### FW-01: firewall rules

- **Interfaces → WAN:** unchecked *Block private networks* (lab only: the simulated internet `192.168.54.0/24` is a private range).
- **WAN rules** (destination WAN address): UDP 500 (ISAKMP), UDP 4500 (NAT-T), ESP.
- **IPsec rule:** `192.168.2.0/24` → `192.168.1.0/24`, any protocol ("Allow VPN clients to CORP-LAN").

### Client: LT-01

- Imported `LangLabs VPN CA` into **Local Computer → Trusted Root Certification Authorities**.
- Created the connection in Settings (Windows built-in, IKEv2, user name and password), then applied the settings the GUI can't:

```powershell
Set-VpnConnectionIPsecConfiguration -ConnectionName "LangLabs VPN" -EncryptionMethod AES256 `
  -IntegrityCheckMethod SHA256 -DHGroup Group14 -CipherTransformConstants AES256 `
  -AuthenticationTransformConstants SHA256128 -PfsGroup PFS2048 -Force
Set-VpnConnection -Name "LangLabs VPN" -SplitTunneling $true
Add-VpnConnectionRoute -ConnectionName "LangLabs VPN" -DestinationPrefix "192.168.1.0/24"
```

- *Verified:* VPN adapter received `192.168.2.1`; `ping 192.168.1.2` replies through the tunnel; internet stays local (split tunnel); FW-01 Status Overview shows Phase 1 up and Phase 2 INSTALLED (`192.168.1.0/24` ↔ `192.168.2.1/32`); DC-01 logged NPS event 6272 (access granted).
- *Known limitation:* with split tunnel, Windows uses the local network's DNS, so internal names (`*.langlabs.internal`) don't resolve over the VPN. Fine while remote access is by IP; see Roadmap.

### Lessons learned

The built-in Windows IKEv2 client is a lot of work per device: a trusted CA certificate, encryption settings with no GUI (PowerShell or registry only), manual routes for split tunnel, and split-DNS rules. In production this is either deployed automatically (GPO/Intune/RMM) or replaced with an app-based VPN (OpenVPN, FortiClient, WireGuard) that bundles the configuration. That trade-off is the main reason most small businesses use an SSL VPN client instead.

## 10. Network emulation in GNS3 (switch layer)

Goal: replace the flat VMware LAN segment with a real switch (SW-01) so VLANs can be added next. Phase 1 rebuilt the existing flat network inside GNS3 with no addressing changes.

- **Installed GNS3** (local server on the Windows host; the GNS3 VM isn't needed for VMware VMs and the built-in switch).
- **Added FW-01 and DC-01 as VMware VM templates.**
  - Settings: adapter type **e1000e** (matched to each VM's `ethernetN.virtualDev` in its `.vmx`, so the guest sees the same NIC and keeps its IP settings); **Linked base VM: off** (GNS3 runs the real VM, not a copy); **On close: send the shutdown signal**; FW-01 with **2 adapters** in WAN/LAN order (GNS3 Ethernet0 = `em0`, Ethernet1 = `em1`).
  - *Why:* a different adapter type looks like a new NIC to the guest, which would drop DC-01's static IP and could re-trigger OPNsense interface assignment.
- **Created host-only VMnets** for GNS3's cables (VMnet10–15, DHCP off) and limited GNS3's VMware range to them (Preferences → VMware → Advanced local settings).
- **Installed VMware Tools** on DC-01 and IT-01, and the `os-vmware` plugin on FW-01.
  - *Why:* GNS3's graceful stop uses VMware's soft power operations, which need Tools running in the guest. Without them, stopping a node hangs.
- **Built the topology:**
  - **SW-01:** GNS3 built-in Ethernet switch, all ports access VLAN 1 (same as the old flat segment).
  - **FW-01 Ethernet1 (LAN)** and **DC-01** → SW-01.
  - **FW-01 Ethernet0 (WAN)** → a **Cloud** node bound to *VMware Network Adapter VMnet8*. GNS3 takes over every adapter of a VM it starts, so a Workstation-side "Custom: VMnet8" setting is overwritten; the WAN has to be cabled through the Cloud. The MAC is unchanged, so VMware's DHCP returned the same `192.168.54.131` lease and the VPN target and certificate still match.
  - **IT-01** → a **Cloud** node bound to VMnet19 (host-only, DHCP off, outside GNS3's range). IT-01 is a Windows 11 VM with a vTPM, so it's encrypted, and GNS3 can't control encrypted VMs (see Design decisions). It runs from Workstation and is patched into SW-01 like a PC plugged into a wall port.
  - **LT-01** stays outside GNS3 on VMnet8 (the "internet").
- **Start order:** FW-01 → DC-01 from GNS3, then IT-01 from Workstation. Stop GNS3 nodes from GNS3 only.
- *Verified:* IT-01 received `192.168.1.141` / gateway `192.168.1.1` by DHCP; pings to `192.168.1.1` (TTL 64) and `192.168.1.2` (TTL 128) succeed; `nslookup dc-01.langlabs.internal` answered by DC-01; `ping 8.8.8.8` and external DNS work. FW-01 console shows WAN `em0` = `192.168.54.131`.
- Also updated FW-01 to OPNsense 26.7.11 during this step (snapshot first).
- **VMnet plan** (Windows hosts allow only VMnet0–19): 0/1/8 VMware defaults (8 = simulated internet) · 10–15 GNS3 pool · 16–17 spare · 18 LT-01 · 19 IT-01.
- Problems hit: [troubleshooting #10–13](../troubleshooting/troubleshooting.md#10-gns3-overwrote-fw-01s-wan-adapter).

## Roadmap

- [x] Group Policy: restrict sign-in to admin workstations
- [x] Group Policy: domain password and lockout policy
- [x] Group Policy: logon banner
- [ ] Restrict RDP to DC-01 to IT-01 only (DHCP static mapping for IT-01 + firewall rule)
- [ ] Fine-grained password policy for admin accounts
- [ ] Group descriptions, once groups have assigned purposes
- [x] LDAPS + AD sign-in for FW-01
- [ ] Replace self-signed LDAPS certificate with AD Certificate Services (auto-renewal)
- [ ] Separate local break-glass account on FW-01 (distinct from AD `tlang.admin`)
- [ ] Key-based SSH for `tlang.admin`; disable password login
- [ ] External NTP source for the PDC emulator
- [ ] FS-01 file server: department shares, NTFS/share permissions, AGDLP
- [x] Remote laptop (LT-01) + IPsec IKEv2 VPN on FW-01, authenticated by NPS/RADIUS
- [ ] VPN: internal name resolution (full tunnel, or split-DNS rule in the deployment profile) before FS-01 or domain-joined laptops
- [ ] VPN: deploy the CA certificate by GPO and the connection profile by script, instead of by hand
- [ ] VPN: tighten the IPsec rule from "any" to the services remote users need
- [ ] OpenVPN with RADIUS as an app-based comparison to IPsec
- [ ] Windows LAPS for managed local administrator passwords
- [x] GNS3 switch layer: flat network rebuilt behind SW-01 (Phase 1)
- [ ] VLANs on SW-01 with FW-01 as the router (Phase 2)
- [ ] ISP side in GNS3: ISP-SW between the VMnet8 cloud and FW-01's WAN; LT-01 bridged in on VMnet18
- [ ] HOME-RTR (OpenWrt) in front of LT-01 so the VPN crosses NAT on both ends, like a real home user
- [ ] DHCP domain name: hand out `langlabs.internal` instead of `internal` (DHCP option 15)
- [ ] Optional: second DC, Hyper-V host, hybrid identity with Entra ID
