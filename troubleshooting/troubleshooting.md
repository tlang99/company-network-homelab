# Troubleshooting log

Format for each entry: symptom → tests → root cause → fix → lesson.

1. [Workstation can't resolve names](#1-workstation-cant-resolve-names)
2. [`redircmp` fails for a Domain Admin](#2-redircmp-fails-for-a-domain-admin)
3. [Access denied when moving an OU](#3-access-denied-when-moving-an-ou)
4. [Domain password policy not applying](#4-domain-password-policy-not-applying)
5. [FW-01 WAN has no IP address](#5-fw-01-wan-has-no-ip-address)
6. [DC keeps presenting an old LDAPS certificate](#6-dc-keeps-presenting-an-old-ldaps-certificate)
7. [VPN: "Policy match error"](#7-vpn-policy-match-error)
8. [VPN: user name and password not recognized (NPS reason 66)](#8-vpn-user-name-and-password-not-recognized-nps-reason-66)
9. [IPsec config errors caught in swanctl.conf](#9-ipsec-config-errors-caught-in-swanctlconf)

---

## 1. Workstation can't resolve names

**Symptom:** IT-01 couldn't load any website after first boot on `CORP-LAN`.

**Tests**

| Command | Result | What it proved |
|---|---|---|
| `ipconfig /all` | IP in 192.168.1.0/24; gateway/DHCP/DNS = 192.168.1.1 | NIC and DHCP working; LAN side healthy |
| `ping 192.168.1.1` | Replies | Gateway reachable |
| `ping 8.8.8.8` | Replies | Routing and NAT out the WAN work |
| `nslookup google.com` | Failed | Problem isolated to name resolution on FW-01 |

**Root cause:** Unbound runs as a recursive resolver by default, querying root and TLD servers directly. Behind three NAT layers (FW-01, VMware NAT, home router), recursive resolution failed.

**Fix:** Services → Unbound DNS → Query Forwarding → forward to 192.168.54.2 (VMware's NAT device, which proxies DNS to the host's resolvers).

**Lesson:** test one hop at a time. When ping by IP works but names fail, it's DNS.


## 2. Access denied when moving an OU

**Symptom:** moving an OU in ADUC returned "Access is denied," even as a Domain Admin.

**Root cause:** "Protect object from accidental deletion" adds explicit Deny entries for Delete and Delete Subtree. An AD move includes a delete from the old location, and Deny overrides Allow.

**Fix:** View → Advanced Features → OU Properties → Object tab → cleared protection → moved the OU → re-enabled protection.

**Lesson:** "Access denied" on protected objects isn't a permissions gap. The protection is doing its job.

---

## 3. Domain password policy not applying

**Symptom:** after editing the Default Domain Policy, `net accounts /domain` still showed the defaults (minimum length 7, maximum age 42 days, no lockout).

**Root cause:** domain account policy is enforced by the domain controllers, and DC-01 hadn't refreshed Group Policy yet. Running `gpupdate` on a client doesn't change domain account policy.

**Fix:** ran `gpupdate /force` on DC-01; `net accounts /domain` then showed the new values.

**Lesson:** account policies apply at the DC. Refresh policy on the DC when testing them.

---

## 4. FW-01 WAN lost it's IP address

**Symptom:** FW-01 lost internet access; the console and dashboard showed no address on WAN (`em0`).

**Tests:** checked the VM's network adapter (NAT, connected), then `services.msc` on the host PC.

**Root cause:** the **VMware DHCP Service** and **VMware NAT Service** on the host had stopped, so VMnet8 had no DHCP server to lease FW-01 an address.

**Fix:** started both services and set them to Automatic, then renewed the WAN lease on FW-01; WAN returned with `192.168.54.131`.

**Lesson:** in a nested lab, check the hypervisor layer too. A host-side failure can look exactly like a firewall problem.

---

## 5. DC keeps presenting an old LDAPS certificate

**Symptom:** after creating a new self-signed certificate for LDAPS, FW-01 kept receiving an earlier certificate from DC-01, so LDAPS validation failed.

**Root cause:** Active Directory chooses its LDAPS certificate itself. It checks the NTDS service certificate store first, then the computer's Personal store. An earlier certificate left in the NTDS store kept winning.

**Fix:** deleted the old certificate from the NTDS service store (held in the registry under `HKLM\SOFTWARE\Microsoft\Cryptography\Services\NTDS\SystemCertificates\My\Certificates`), then forced AD to reload its certificate without a reboot by importing this LDIF with `ldifde -i -f renew.ldf`:

```
dn:
changetype: modify
add: renewServerCertificate
renewServerCertificate: 1
-
```

**Lesson:** keep exactly one LDAPS certificate on a DC, ideally in the NTDS store so it's the one AD picks, and remove old certificates when replacing it.

**Diagnostic that would have found it in seconds:** from FW-01, `openssl s_client -connect DC-01.langlabs.internal:636 -showcerts` prints the certificate the DC actually presents.

---

## 6. VPN: "Policy match error"

**Symptom:** LT-01 failed to connect with "Policy match error" (error 13868).

**What it meant:** LT-01 reached FW-01, but they couldn't agree on encryption settings (the network path and ports were fine).

**Root cause:** the connection was created in the Settings GUI, which makes a per-user connection. The encryption settings had been applied with `-AllUserConnection`, a different connection, so Windows kept proposing its weak defaults (modp1024), which FW-01 refuses.

**Fix:** ran `Set-VpnConnectionIPsecConfiguration` against the GUI-created connection (without `-AllUserConnection`) to match `aes256-sha256-modp2048`.

**Lesson:** Windows' VPN GUI has no encryption settings. Policy match errors are almost always a proposal mismatch; compare the client's settings with the server's proposals (FW-01's IPsec log lists the proposals received).

---

## 7. VPN: user name and password not recognized (NPS reason 66)

**Symptom:** after the encryption fix, Windows reported that the user name and password weren't recognized, or the authentication protocol wasn't permitted.

**Tests:** DC-01 Event Viewer → Custom Views → Server Roles → Network Policy and Access Services showed **event 6273, reason code 66**: "The user attempted to use an authentication method that is not enabled on the matching network policy." The same event showed the request came from FW-01 (`192.168.1.1`, so the shared secret matched) and matched the VPN network policy (so group and NAS Port Type conditions passed), with EAP Type empty.

**Root cause:** the NPS VPN wizard left the policy's **EAP Types** list empty and enabled only the non-EAP "MS-CHAP-v2" checkbox. Windows' IKEv2 client uses EAP-MSCHAPv2, a different method.

**Fix:** Network policy → Constraints → Authentication Methods → EAP Types → Add **Microsoft: Secured password (EAP-MSCHAP v2)**; unchecked the unused non-EAP methods. Next attempt logged event 6272 (access granted).

**Lesson:** Windows' VPN error text is vague; the NPS event's reason code says exactly which step failed.

---

## 8. IPsec config errors caught in swanctl.conf

**Symptom:** none yet. Reviewing the generated strongSwan config (VPN → IPsec → Mobile & Advanced Settings → swanctl.conf) before the first test showed problems the GUI didn't make obvious.

**Found:**
- `local_addrs` set to the LAN address `192.168.1.1` instead of the WAN address, so FW-01 wouldn't have answered IKE on the WAN.
- No `remote` section: the Remote Authentication entry had never saved, so the connection had no way to authenticate users.
- `default` still selected in both proposal lists, which would have allowed weaker algorithms.

**Fix:** corrected local addresses, re-added Remote Authentication (EAP RADIUS, `%any`), and removed `default` from the IKE and ESP proposals; the regenerated file showed `local_addrs = 192.168.54.131`, a `remote` block with `auth = eap-radius`, and strong-only proposals.

**Lesson:** the GUI is a front end to a config file. Reading the generated file is a quick way to check the configuration before testing.

---

## 10. GNS3 overwrote FW-01's WAN adapter

**Symptom:** after FW-01 was started from GNS3, the console showed `WAN (em0) ->` with no address; LAN clients got "Destination host unreachable" from `192.168.1.1` for internet addresses.

**Tests:** FW-01's VM settings showed both adapters on GNS3 VMnets (VMnet10 and VMnet11). The `.vmx` had `ethernet0.displayname = "VMnet8"` but `ethernet0.vnet = "VMnet10"`.

**Root cause:** GNS3 assigns its own VMnet to every adapter of a VM it starts, including adapters set to Custom in Workstation. The WAN was on a VMnet with nothing else on it.

**Fix:** cabled FW-01 Ethernet0 to a Cloud node bound to *VMware Network Adapter VMnet8*, then reconfigured the WAN (`configctl interface reconfigure wan`). `ifconfig em0` showed `192.168.54.131` with the original MAC.

**Lesson:** once GNS3 manages a VM, all of its connections are made on the GNS3 canvas.

---

## 11. GNS3 stop and update requests time out

**Symptom:** "Operation timeout … Timeout after 60 seconds" on node updates; *Stop all devices* left GNS3 stuck on "Waiting for localhost:3080".

**Tests:** the `.vmx` files showed VMware Tools not installed (`tools.remindInstall`), and one VM had `cleanShutdown = "FALSE"`.

**Root cause:** GNS3's graceful stop uses VMware soft power operations, which require VMware Tools in the guest. With no Tools, the request waits for an answer that never comes and the GNS3 server stops responding.

**Fix:** shut the guests down from inside, restarted GNS3, then installed VMware Tools on the Windows VMs and the `os-vmware` plugin on OPNsense.

**Lesson:** when a hypervisor action hangs, check what the guest has to do to complete it.

---

## 12. GNS3 can't start IT-01 (encrypted VM)

**Symptom:** every GNS3 action on IT-01 timed out after 60 seconds; Workstation showed a lock icon on the VM; GNS3 had not rewired its NIC (`ethernet0.connectiontype` still `pvn`).

**Tests:** ran GNS3's command by hand: `vmrun -T ws start "<path>\IT-01.vmx" nogui`. vmrun stopped at `Encrypted virtual machine password:`.

**Root cause:** Windows 11 VMs in Workstation have a vTPM, which requires VM encryption. GNS3 runs vmrun in the background and has no way to supply the password, so each request hangs until it times out.

**Fix:** kept IT-01 encrypted; set its adapter to VMnet19 (host-only, DHCP off, outside GNS3's VMnet range) and connected it to SW-01 through a Cloud node. IT-01 is started from Workstation.

**Lesson:** run the underlying command yourself to see the prompt or error a tool is hiding.

---

## 13. VMware default folder pointed at an old OneDrive path

**Symptom:** a search of `Documents` didn't find the VMs; they were under `C:\Users\<user>\OneDrive\Documents\Virtual Machines` even though OneDrive wasn't installed.

**Root cause:** uninstalling OneDrive doesn't reset Windows' known-folder locations. `HKCU\…\Explorer\User Shell Folders` still pointed Documents, Pictures, Music and Videos (and their GUID entries) at `OneDrive\…`, and VMware's default VM folder follows Documents.

**Fix:** copied the folders' contents to `%USERPROFILE%\…`, reset the eight registry values to `%USERPROFILE%\Documents` etc., signed out and in, and re-opened the VMs from the new location ("I Moved It", which keeps MAC addresses).

**Lesson:** an app's default path comes from the OS; check where the OS thinks the folder is.
