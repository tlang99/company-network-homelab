# Design decisions

| Decision | Reason |
|---|---|
| OPNsense over pfSense | Direct ISO download and offline install; pfSense CE licensing is in flux |
| ZFS on FW-01 | Resilient to sudden power-off (common in a lab); enables config snapshots |
| LAN segment for the inside network | VMware runs no DHCP server on LAN segments, so lab DHCP has no conflict |
| `langlabs.internal` domain name | `.internal` is reserved by ICANN for private use, so it can't collide with a real public domain; `.local` avoided due to mDNS conflicts |
| DHCP on firewall, DNS on DC | Common small-office setup; DC is handed out as DNS via DHCP option 6 |
| Unbound forwarding instead of recursion | Recursive resolution failed behind multiple NAT layers; forwarding is more reliable here |
| Separate admin and daily-use accounts | A compromised daily account doesn't hand over admin rights |
| Dedicated admin workstation (IT-01) + RSAT | Domain controllers aren't used for routine admin work |
| Flat Users OU with department groups | Small organization; groups handle access, OUs handle policy |
| AD-integrated reverse zone, secure updates | Replicates with AD; only authenticated domain members can register records |
| Password policy: length over rotation, lockout at 10 | Follows current NIST guidance: long passwords, no forced expiration, lockout limits guessing without easy lockout abuse |
| Default Domain Policy limited to account policies | Microsoft guidance; `dcgpofix` recovery would erase other settings; purpose-named GPOs are easier to troubleshoot and unlink |
| SSH on LAN only, root login disabled | Management plane is never exposed to the WAN; actions tied to a named account |
| IPsec IKEv2 for remote access | Built into Windows (no client install); chosen to learn IPsec. Trade-off found in practice: heavy per-device setup (CA cert, crypto via PowerShell, routes) compared with app-based VPNs |
| VPN pool `192.168.2.0/24` | Doesn't overlap CORP-LAN or the lab WAN. Known trade-off: `192.168.2.x` (and CORP-LAN's `192.168.1.x`) are common home-router ranges, so a real remote user on such a network would hit routing conflicts. Production would use an uncommon `10.x` range for both |
| LDAPS for firewall sign-in, by FQDN | Encrypts credentials in transit; the FQDN matches the DC certificate so the TLS check passes |
| Dedicated LDAP bind account | Limits what a leaked firewall config exposes; the account only reads the directory |
| Firewall sign-in limited to `SG-Firewall-Admins` | Least privilege: Extended Query controls who can sign in, Limit groups controls which groups grant rights |
| Local Database kept as fallback | Avoids lockout if DC-01 or the LDAPS certificate fails |
| Self-signed LDAPS certificate | Quick to stand up in a lab; production would use AD CS for automatic renewal |
| RADIUS (NPS) for VPN sign-in, not LDAP | Windows' IKEv2 client sends an MS-CHAPv2 hash, which LDAP can't verify; NPS checks it against AD |
| NPS on DC-01 | Small organization with no spare server; production would use a member server |
| Dedicated `SG-VPN-Users` group | Least privilege: office-only staff don't need remote access, and access is revoked by removing one group membership |
| Certificate for the VPN server, not a pre-shared key | Windows' IKEv2 client doesn't support PSK, and a PSK shared by every user lets anyone holding it impersonate the VPN server |
| Strong-only proposals (`aes256-sha256-modp2048`) | Windows defaults include modp1024, SHA1 and 3DES; the firewall refuses them, so clients are configured to match |
| RADIUS over UDP, not RadSec | NPS doesn't support RADIUS over TLS; traffic stays on CORP-LAN, protected by a long shared secret and required Message-Authenticator |
| Split tunnel | Only CORP-LAN traffic uses the VPN, so remote users' internet traffic doesn't load the office link. Known gap: internal DNS names don't resolve; revisit with full tunnel when FS-01 or domain-joined laptops arrive |
| *Block private networks* off on WAN | Lab only: the simulated internet is a private range. On a real internet-facing WAN it stays on |
| GNS3 for the switch layer | Free, runs the existing VMware VMs unchanged, and its built-in switch supports access and 802.1Q trunk ports for the VLAN phase |
| GNS3 local server, no GNS3 VM | The GNS3 VM is only needed for QEMU/Docker appliances; VMware VMs and the built-in switch run on the local server |
| FW-01 WAN through a Cloud node on VMnet8 | GNS3 overwrites every adapter of a VM it starts, so the WAN must be cabled in GNS3. The Cloud keeps it on VMware's NAT network with the same lease, so the VPN and its certificate are unaffected |
| IT-01 kept encrypted (vTPM), bridged in with a Cloud node | GNS3 drives VMs through `vmrun`, which stops at a password prompt for encrypted VMs, so GNS3 can't start them. Keeping the vTPM keeps Windows 11 supported; IT-01 runs from Workstation and joins SW-01 through VMnet19 |
| VMware Tools in every guest | GNS3's graceful stop uses VMware soft power operations, which need Tools; without them stop requests hang |
