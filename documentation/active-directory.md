# Active Directory

Domain: `langlabs.internal` · NetBIOS: `LANGLABS` · DC: `DC-01`

## OU structure

```
langlabs.internal
├── Computers               (built-in; new joins redirected to Desktops)
├── Domain Controllers      (built-in; DC-01 stays here)
└── LANGLABS
    ├── Groups
    ├── Servers
    ├── Users
    │   ├── Admins
    │   └── Standard Users
    └── Workstations
        ├── Admin           (IT-01)
        ├── Desktops        (default for new computer joins)
        └── Laptops
```

## Design rules

- **One top-level company OU (`LANGLABS`).** GPOs linked here reach everything managed, and nothing built-in.
- **No department OUs.** Small organization with no per-department policies or delegation. Departments are represented as security groups instead.
- **No restrictive GPOs linked at `OU=Users`.** Standard-user policies link to `Standard Users` so they never reach `Admins`.
- **Admin workstations get their own OU** (`Workstations/Admin`). They inherit company-wide workstation policies from `Workstations`, while admin-specific policies link directly to `Admin`.
- **Laptops separated from desktops** for laptop-specific policies (encryption, VPN, power).
- **Deletion protection stays on** for all OUs. Moving an OU requires temporarily disabling it — see [troubleshooting #3](../troubleshooting/troubleshooting.md#3-access-denied-when-moving-an-ou).

## Accounts

| Account | OU | Purpose | Groups |
|---|---|---|---|
| `tlang.admin` | Users/Admins | Domain administration from IT-01 | Domain Admins |
| `tlang` | Users/Standard Users | Daily-use standard account | SG-IT, SG-AllUsers |
| `ldaps.service` | Users | LDAP bind account for FW-01; read-only directory searches | None beyond default |

Admin and daily-use accounts are kept separate: the account used for normal work never holds admin rights.

## Security groups

| Group | Purpose |
|---|---|
| SG-AllUsers | All human staff (excludes service and admin accounts, unlike Domain Users) |
| SG-IT | IT department |
| SG-Marketing | Marketing department |
| SG-Firewall-Admins | May sign in to the FW-01 web GUI with AD credentials (full admin) |
| SG-VPN-Users | May connect to the remote-access VPN (enforced by NPS) |

Group descriptions will be finalized once groups are assigned to resources (file shares, GPO filtering).

## Group Policy

| GPO | Linked to | Setting | Purpose |
|---|---|---|---|
| Domain - Logon Banner | Domain root | Interactive logon message title and text | Authorized-use notice before sign-in on all machines |
| Default Domain Policy | Domain root | Password and lockout policy (12-char minimum, no expiration, history 24, lockout after 10) | Domain-wide account policy |
| Admin Workstations - Logon Restrictions | Workstations/Admin | Allow log on locally = Administrators | Only admins can sign in to admin workstations |
