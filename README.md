# LangLabs Network Lab

A simulated small-business network built in VMware Workstation Pro to practice Active Directory, DNS, DHCP, firewalling and remote access. Every step is documented with what was done, why, and how it was verified.

## Topology

```mermaid
flowchart TB
    INET["Internet"]
    HOME["Home router"]

    subgraph VMNET8["VMnet8 — VMware NAT (simulated ISP) · 192.168.54.0/24"]
        NAT["VMware NAT device<br/>192.168.54.2<br/>gateway + DNS proxy"]
        REMOTE["Remote host<br/>(planned — VPN)"]
    end

    FW["FW-01 · OPNsense<br/>WAN em0: DHCP (VMnet8)<br/>LAN em1: 192.168.1.1/24"]

    subgraph CORPLAN["CORP-LAN — LAN segment (virtual switch) · 192.168.1.0/24 · langlabs.internal"]
        DC["DC-01 · Windows Server 2025<br/>192.168.1.2 (static)<br/>AD DS, DNS"]
        IT["IT-01 · Windows 11 Pro<br/>DHCP<br/>management workstation"]
    end

    INET --- HOME --- NAT --- FW
    FW --- DC
    FW --- IT
    REMOTE -.-> NAT
```

## Inventory

| Host | Role | OS | Network | IP |
|---|---|---|---|---|
| FW-01 | Edge firewall / router, DHCP | OPNsense 26.7 | WAN: VMnet8 (NAT) · LAN: CORP-LAN | WAN: DHCP · LAN: 192.168.1.1/24 |
| DC-01 | Domain controller, DNS | Windows Server 2025 (Evaluation) | CORP-LAN | 192.168.1.2 (static) |
| IT-01 | Management workstation | Windows 11 Pro | CORP-LAN | DHCP |

## Addressing

| Item | Value |
|---|---|
| LAN subnet | 192.168.1.0/24 |
| Default gateway | 192.168.1.1 (FW-01) |
| DHCP server | FW-01 (Dnsmasq) |
| DHCP pool | 192.168.1.100 – 192.168.1.199 (OPNsense default) |
| Static range | 192.168.1.2 – 192.168.1.99 (infrastructure) |
| DNS for clients | 192.168.1.2 (DC-01), handed out via DHCP option 6 |
| AD domain | langlabs.internal |

## Build log

### 1. Firewall (FW-01)

- **Created FW-01** in VMware with two network adapters: one on VMnet8 (NAT), one on the `CORP-LAN` LAN segment.
  - *Why:* a firewall has to sit between two networks to filter traffic between them. A LAN segment was chosen for the inside network because VMware runs no DHCP server on LAN segments, leaving DHCP fully under lab control.
- **Installed OPNsense** (ZFS, stripe, single disk).
  - *Why ZFS:* more resilient to sudden power-off, which happens often in a lab, and enables configuration snapshots.
- **Assigned interfaces** by matching MAC addresses in VMware to the installer's interface list: `em0` = WAN (VMnet8), `em1` = LAN (`CORP-LAN`).
  - *Verified:* console shows `LAN (em1) → 192.168.1.1/24` and `WAN (em0) → DHCP` with an address from 192.168.54.0/24.
- **Left defaults for routing, NAT and DHCP.** FW-01 routes between LAN and WAN, performs outbound NAT, and serves DHCP on the LAN.

### 2. Management workstation (IT-01)

- **Created IT-01** (Windows 11 Pro) on `CORP-LAN` as the dedicated admin machine for FW-01 and, later, the domain.
  - *Why:* administrative work is done from a management workstation rather than by logging in to servers directly.
- **Found and fixed a DNS failure.** IT-01 could reach the internet by IP but couldn't resolve names. Cause: Unbound's default recursive mode failing behind three NAT layers. Fixed by switching Unbound to forwarding mode (upstream: 192.168.54.2).
  - *Verified:* `nslookup google.com` resolves through FW-01.
  - Full write-up: [docs/troubleshooting.md](docs/troubleshooting.md#1-workstation-cant-resolve-names)

### 3. Firewall hardening

- **Enabled SSH on the LAN interface only.**
  - *Why:* the firewall's management plane should never be reachable from the WAN.
- **Root login over SSH disabled** (OPNsense default, confirmed).
- **Created a separate admin account, `tlang.admin`,** for SSH access.
  - *Why:* avoids logging in as root directly; actions are tied to a named account.
- **Current state:** password authentication is enabled. Planned: switch `tlang.admin` to key-based authentication and disable password login.

### 4. Domain controller (DC-01)

- **Created DC-01** (Windows Server 2025, Desktop Experience) on `CORP-LAN`.
- **Set a static IP:** 192.168.1.2/24, gateway 192.168.1.1, DNS 192.168.1.1.
  - *Why the static IP:* clients and DNS records must always find the DC at the same address. It sits outside the DHCP pool to avoid conflicts.
  - *Why DNS pointed at FW-01 at first:* before promotion, nothing on DC-01 answers DNS. It needed working DNS for activation and updates.
- **Installed the AD DS role** and management tools.
- **Promoted DC-01** to a domain controller in a new forest: `langlabs.internal`. The DNS Server role was installed automatically during promotion.
  - *Why `.internal`:* ICANN reserved `.internal` for private use in 2024, so it can never collide with a real public domain. `.local` was avoided because it conflicts with mDNS (Apple Bonjour, Linux Avahi).
- **Updated DC-01's DNS client settings:** preferred 192.168.1.2 (itself), alternate 127.0.0.1 (loopback).
  - *Why:* Microsoft's guidance for a single DC is to point at its own IP, with loopback only as a secondary entry.
- **Set FW-01 (192.168.1.1) as the DNS forwarder** on DC-01.
  - *Why:* DC-01 answers for `langlabs.internal` and forwards everything else to the firewall.
  - *Verified:* `nslookup langlabs.internal` returns 192.168.1.2; `nslookup google.com` returns a non-authoritative answer.
- **Enabled RDP on DC-01** as a fallback management path. Day-to-day AD management is planned from IT-01 using RSAT.

### 5. Pointing clients at the domain's DNS

- **DHCP option 6 (dns-server) on FW-01 set to 192.168.1.2** (Services → Dnsmasq DNS & DHCP → DHCP Options, LAN interface).
  - *Why:* domain members must use a DNS server that holds the AD SRV records (`_ldap._tcp.dc._msdcs.langlabs.internal`), or they can't find a domain controller.
- **Unbound domain override on FW-01:** `langlabs.internal` → 192.168.1.2.
  - *Why:* anything still querying the firewall, including the firewall itself, can resolve the domain. Only the domain is sent to DC-01, so there's no forwarding loop.

### DNS resolution path

```
Client → DC-01 (192.168.1.2)
           ├─ langlabs.internal → answered by DC-01 (authoritative)
           └─ everything else  → FW-01 Unbound (192.168.1.1)
                                    → VMware NAT (192.168.54.2) → host PC → internet
```

## Design decisions

| Decision | Reason |
|---|---|
| OPNsense over pfSense | Direct ISO download and offline install; pfSense CE licensing is in flux |
| LAN segment for the inside network | No VMware DHCP server to conflict with lab DHCP |
| `langlabs.internal` | Reserved private-use TLD; avoids public-domain collisions and `.local`/mDNS conflicts |
| DHCP on firewall, DNS on DC | A common small-office setup; the DC gets clients via option 6 |
| Separate admin accounts | Daily-use accounts never hold admin rights |
| Dedicated management workstation | Admin tools run from IT-01 instead of logging in to servers |

## Roadmap

- [ ] Join IT-01 to `langlabs.internal`; install RSAT
- [ ] OU structure (users, computers, groups, admins) and redirect default computer container
- [ ] Separate AD admin account; standard user accounts
- [ ] Reverse lookup zone (192.168.1.0/24)
- [ ] Key-based SSH for `tlang.admin`; disable password login
- [ ] Group Policy: password policy, mapped drives, workstation restrictions
- [ ] FS-01 file server: department shares, NTFS/share permissions, AGDLP
- [ ] Remote host on VMnet8 + VPN on FW-01
- [ ] Optional: VLANs, DHCP on a Windows server, second DC, Hyper-V host, hybrid identity with Entra ID

## Notes

- Windows Server is the 180-day evaluation edition. Check remaining time with `slmgr /dlv`.
- No passwords or secrets are stored in this repository.
