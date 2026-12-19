# Troubleshooting log

Each entry follows the same format: symptom → tests → root cause → fix → lesson.

## Contents

1. [Workstation can't resolve names](#1-workstation-cant-resolve-names)

---

## 1. Workstation can't resolve names

**Symptom**

After first boot on `CORP-LAN`, IT-01 couldn't load any website. FW-01 was running and IT-01 had received a DHCP lease.

**Tests** (run on IT-01)

| Command | Result | What it proved |
|---|---|---|
| `ipconfig /all` | IP in 192.168.1.0/24; gateway, DHCP and DNS = 192.168.1.1 | NIC works; IT-01 reached FW-01's DHCP; LAN side healthy |
| `ping 192.168.1.1` | Replies | Layer 3 connectivity to the gateway |
| `ping 8.8.8.8` | Replies | FW-01 is routing and NATing out its WAN; internet path works by IP |
| `nslookup google.com` | Failed via FW-01 | Problem isolated to name resolution on the firewall |

**Root cause**

OPNsense's DNS service, Unbound, runs as a recursive resolver by default: it walks the DNS hierarchy itself, starting at the root servers, instead of asking one upstream server. In this lab, DNS traffic passes through three NAT layers (FW-01, VMware's NAT device on VMnet8, and the home router). Recursive resolution failed through that path, while forwarding a query to a single upstream resolver worked.

**Fix**

Switched Unbound to forwarding mode in the OPNsense web GUI (Services → Unbound DNS → Query Forwarding), forwarding to 192.168.54.2, VMware's NAT device, which proxies DNS to the host PC's resolvers.

*Verified:* `nslookup google.com` on IT-01 resolves through FW-01.

**Lesson**

Test one hop at a time: local config → gateway → internet by IP → DNS. When ping by IP works but names fail, it's DNS. Recursive vs. forwarding resolution is a real design choice; behind multiple NAT layers, forwarding is more reliable.
