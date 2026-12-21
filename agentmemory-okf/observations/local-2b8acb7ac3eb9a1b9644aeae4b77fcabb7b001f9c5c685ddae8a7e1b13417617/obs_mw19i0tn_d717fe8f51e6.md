---
type: CommandRun
title: Inspected nftables firewall rules on Proxmox node
description: Remote SSH listing of nftables input chain rules
resource: agentmemory://observation/obs_mw19i0tn_d717fe8f51e6
tags: ["nftables", "Proxmox firewall", "SSH remote command", "input chain policy drop", "network service port rules", "commandrun"]
timestamp: 2026-11-03T22:31:08.453764+00:00
source: agentmemory
session_id: local-2b8acb7ac3eb9a1b9644aeae4b77fcabb7b001f9c5c685ddae8a7e1b13417617
importance: 5
confidence: 1
---
# Summary

Remote inspection revealed a default-deny nftables input chain with many interface- and service-specific accepts. This matters because the firewall is intentionally permissive for LAN services and multicast while dropping invalid and loopback-spoof traffic. The output truncation means only part of the requested rule range was captured.

## Facts
- Ran a 30-second timeout SSH command to pve.root to list nft ruleset lines 100-175, with output capped at 80 lines.
- The ruleset contains table inet filter with set wan_ips of type ipv4_addr.
- The input chain has policy drop and accepts established and related traffic.
- Invalid packets are dropped with counters; non-loopback traffic to 127.0.0.0/8 and ::1 is logged and dropped.
- Traffic on eno1, eno2, eno3, eno4, vmbr0, podman interfaces, and veth interfaces is accepted.
- MariaDB TCP 3306 is accepted on eno1, with an additional allow for source 98.96.55.218.
- LAN SMB and NetBIOS rules accept TCP 445, TCP 139, and UDP 137-138 from 192.168.88.0/24 on eno1.
- SSH is allowed on eno1, and Atuin sync TCP 8888 is allowed from 192.168.88.0/24.
- A TACHUS DHCP rule accepts TCP source 67 to destination 68 from 136.244.0.0/18 on eno1.
- Bonjour multicast 224.0.0.251 port 5353 and SSDP 239.255.255.250 port 1900 are accepted.
- General service rules include HTTP 80, HTTPS 443, IMAP 143 and 993, SSH 8020, X11 6000, PLEX ports, STORJ 28967, IRC 6697, and NTP 123.
- The provided observation was truncated after the NTP rule around line 54, so later rules in the requested range are not visible.

## Concepts
- nftables
- Proxmox firewall
- SSH remote command
- input chain policy drop
- network service port rules

_Importance: 5 · Confidence: 1_
