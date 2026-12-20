# LangLabs Network Lab

A simulated small-business network built in VMware Workstation Pro to practice Active Directory, DNS, DHCP, firewalling and remote access. Each step is documented with what was done, why, and how it was verified.

## Topology

```mermaid
flowchart TB
    INET["Internet"]
    HOME["Home router"]

    subgraph VMNET8["VMnet8 — VMware NAT (simulated ISP) · 192.168.54.0/24"]
        NAT["VMware NAT device<br/>192.168.54.2"]
        REMOTE["Remote host<br/>(planned — VPN)"]
    end

    FW["FW-01 · OPNsense<br/>WAN em0: DHCP · LAN em1: 192.168.1.1"]

    subgraph CORPLAN["CORP-LAN · 192.168.1.0/24 · langlabs.internal"]
        DC["DC-01 · Server 2025<br/>192.168.1.2 · AD DS, DNS"]
        IT["IT-01 · Windows 11 Pro<br/>Admin workstation · RSAT"]
    end

    INET --- HOME --- NAT --- FW
    FW --- DC
    FW --- IT
    REMOTE -.-> NAT
```

## Inventory

| Host | Role | OS | IP |
|---|---|---|---|
| FW-01 | Firewall / router, DHCP | OPNsense 26.7 | WAN: DHCP · LAN: 192.168.1.1 |
| DC-01 | Domain controller, DNS | Windows Server 2025 (Eval) | 192.168.1.2 (static) |
| IT-01 | Admin workstation (domain-joined) | Windows 11 Pro | DHCP |

Domain: `langlabs.internal` · LAN: `192.168.1.0/24` · DHCP pool: `.100–.199`

## Documentation

| Document | Contents |
|---|---|
| [Build log](documentation/build-log.md) | Step-by-step build with reasoning and verification |
| [Active Directory](documentation/active-directory.md) | OU structure, groups, accounts and policy rules |
| [Design decisions](documentation/design-decisions.md) | Why each major choice was made |
| [Troubleshooting](troubleshooting/troubleshooting.md) | Problems hit along the way and how they were solved |

## Status

**Done:** firewall, DNS design, domain controller, admin workstation, OU structure, reverse DNS, admin workstation sign-in restriction (GPO), domain password and lockout policy, logon banner, AD sign-in for FW-01 (LDAPS)

**Next:**
- [ ] Restrict RDP to the DC to the admin workstation
- [ ] FS-01 file server and department shares
- [ ] Remote host + IPsec VPN with RADIUS sign-in (in progress)

Full roadmap: [build log](documentation/build-log.md#roadmap)

> No passwords or secrets are stored in this repository.
