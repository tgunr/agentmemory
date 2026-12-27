---
type: CommandRun
title: pro.local DNS resolution and SSH connection on mini
description: Diagnostic command run on mini host to inspect hostname resolution
resource: agentmemory://observation/obs_mtdab92w_046bb42d8e38
tags: ["DNS resolution", "mDNS/Bonjour", "dscacheutil", "SSH connection", "link-local IPv6", "/etc/hosts", "commandrun"]
timestamp: 2026-08-28T18:27:59.284746+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic terminal command on mini to determine how pro.local resolves. dscacheutil (macOS DNS/Bonjour resolver) returns both IPv6 and IPv4 addresses for pro.local, while getent and /etc/hosts show no direct entry. SSH connects successfully to the IPv6 link-local address fe80::c31:926e:e16e:8fe8 on interface en1, indicating name resolution works via mDNS/link-local rather than /etc/hosts.

## Facts
- dscacheutil resolves pro.local to IPv6 fe80::c31:926e:e16e:8fe8 and fdfa:a54b:a79:464e:185f:c155:156e:9049
- dscacheutil resolves pro.local to IPv4 192.168.88.128
- getent hosts pro.local returned no results
- /etc/hosts contains 10.1.2.1 pve.local and 10.1.2.1 pve.root, but no pro.local entry
- /etc/resolv.conf was grepped but showed no pro-related entries
- SSH verbose output shows connection attempted to fe80::c31:926e:e16e:8fe8%en1 port 22
- SSH connection to pro.local was established successfully

## Concepts
- DNS resolution
- mDNS/Bonjour
- dscacheutil
- SSH connection
- link-local IPv6
- /etc/hosts

## Files
- `/etc/hosts`
- `/etc/resolv.conf`

_Importance: 4 · Confidence: 1_
