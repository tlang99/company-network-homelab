# LangLabs Network Lab

A simulated small-business network built in VMware Workstation Pro and GNS3 to practice Active Directory, DNS, DHCP, firewalling and remote access. Each step is documented with what was done, why, and how it was verified.

## Topology

```mermaid
flowchart TB
    INET["Internet"]
    HOME["Home router"]

    subgraph VMNET8["VMnet8 — VMware NAT (simulated ISP) · 192.168.54.0/24"]
        NAT["VMware NAT device<br/>192.168.54.2"]
        LT["LT-01 · Windows 11 Pro<br/>Remote laptop · 192.168.54.134<br/>VPN address 192.168.2.x"]
    end

    FW["FW-01 · OPNsense<br/>WAN em0: 192.168.54.131 (DHCP) · LAN em1: 192.168.1.1<br/>IPsec IKEv2 VPN · pool 192.168.2.0/24"]

    subgraph CORPLAN["CORP-LAN · 192.168.1.0/24 · langlabs.internal (GNS3)"]
        SW["SW-01 · GNS3 Ethernet switch<br/>VLAN 1"]
        DC["DC-01 · Server 2025<br/>192.168.1.2 · AD DS, DNS, NPS (RADIUS)"]
        IT["IT-01 · Windows 11 Pro<br/>Admin workstation · RSAT · DHCP"]
    end

    INET --- HOME --- NAT --- FW
    FW --- SW
    SW --- DC
    SW --- IT
    LT --- NAT
    LT -. "IPsec IKEv2 tunnel<br/>(UDP 500/4500)" .-> FW
    FW -. "RADIUS (UDP 1812)" .-> DC
```

## Inventory

| Host | Role | OS | IP |
|---|---|---|---|
| FW-01 | Firewall / router, DHCP | OPNsense 26.7.11 | WAN: DHCP · LAN: 192.168.1.1 |
| DC-01 | Domain controller, DNS | Windows Server 2025 (Eval) | 192.168.1.2 (static) |
| SW-01 | Access switch | GNS3 built-in Ethernet switch | — |
| IT-01 | Admin workstation (domain-joined) | Windows 11 Pro | DHCP |
| LT-01 | Remote laptop (VPN client, off-site on VMnet8) | Windows 11 Pro | 192.168.54.134 (DHCP) · VPN 192.168.2.x |

Domain: `langlabs.internal` · LAN: `192.168.1.0/24` · DHCP pool: `.100–.199`

## Documentation

| Document | Contents |
|---|---|
| [Build log](documentation/build-log.md) | Step-by-step build with reasoning and verification |
| [Active Directory](documentation/active-directory.md) | OU structure, groups, accounts and policy rules |
| [Design decisions](documentation/design-decisions.md) | Why each major choice was made |
| [Troubleshooting](troubleshooting/troubleshooting.md) | Problems hit along the way and how they were solved |

## Status

**Done:** firewall, DNS design, domain controller, admin workstation, OU structure, reverse DNS, admin workstation sign-in restriction (GPO), domain password and lockout policy, logon banner, AD sign-in for FW-01 (LDAPS), remote-access VPN (IPsec IKEv2 + NPS/RADIUS), GNS3 switch layer (flat network behind SW-01)

**Next:**
- [ ] VLANs on SW-01 (Servers, Users, IT, Management) with FW-01 routing between them
- [ ] Restrict RDP to the DC to the admin workstation
- [ ] FS-01 file server and department shares

Full roadmap: [build log](documentation/build-log.md#roadmap)

> No passwords or secrets are stored in this repository.
