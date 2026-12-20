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
