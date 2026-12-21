---
type: FileRead
title: Loaded network-infrastructure skill (MikroTik RouterOS/NAT/firewall guide)
description: skill_view returned the full v1.3.0 networking playbook
resource: agentmemory://observation/obs_mx90mfkd_7ef24d6210e2
tags: ["MikroTik RouterOS", "RouterOS firewall rules", "destination NAT (dst-nat)", "hairpin NAT", "srcnat masquerade", "port forwarding / WAN service exposure", "forward chain rule ordering (place-before)", "nftables host firewall", "fileread"]
timestamp: 2026-12-04T13:24:29.389990+00:00
source: agentmemory
session_id: 20261204_072417_38d072
importance: 3
confidence: 1
---
# Summary

The agent loaded the network-infrastructure skill, which documents the procedure for exposing WAN services through the MikroTik router: dst-nat rule, forward filter accept placed above the WAN drop rule, and hairpin NAT with required srcnat masquerade for LAN-to-public-IP access. It also covers PVE/Debian nftables host-firewall debugging and Mac SMB connectivity issues. This establishes the reference procedure before making any router configuration changes.

## Facts
- Skill name: network-infrastructure, version 1.3.0, author: Hermes Agent; tool call succeeded in 1136 ms.
- Scope: MikroTik RouterOS port forwarding, firewall rules, hairpin NAT, WAN service exposure, nftables host-firewall debugging on the PVE/Debian server, and Mac SMB/dedicated-link connectivity failures.
- Tags: mikrotik, routeros, firewall, nat, port-forward, networking, nftables, samba, smb, connectivity, tcpdump.
- Router access via SSH alias: `ssh mikrotik` (defined in ~/.ssh/config).
- Step 1 (dst-nat): `ip firewall nat add chain=dstnat action=dst-nat to-addresses=<INTERNAL_IP> to-ports=<INTERNAL_PORT> protocol=tcp in-interface=ether1 dst-address=<WAN_IP> dst-port=<WAN_PORT>`.
- Step 2 (forward accept): required or traffic is dropped by rule 12 (`drop all from WAN not DSTNATed`); must use `place-before=<DROP_RULE_NUMBER>` — appended rules land below the drop and are dead code.
- Step 3 (hairpin NAT): needed when a LAN tester reaches the service via the WAN IP; requires BOTH dst-nat (chain=dstnat, src-address=<LAN_SUBNET>, dst-address=<WAN_IP>, dst-address-type=local) AND src-nat masquerade (chain=srcnat action=masquerade src-address=<LAN_SUBNET> dst-address=<INTERNAL_IP>).
- Rationale: without masquerade the server replies with source=<INTERNAL_IP>, which the LAN client rejects because it sent to <WAN_IP>.
- Skill output was truncated mid-Step 4 (forward filter for hairpin traffic entering from LAN interfaces).

## Concepts
- MikroTik RouterOS
- RouterOS firewall rules
- destination NAT (dst-nat)
- hairpin NAT
- srcnat masquerade
- port forwarding / WAN service exposure
- forward chain rule ordering (place-before)
- nftables host firewall
- Samba/SMB connectivity
- skill_view
- 防火墙规则
- 端口转发

_Importance: 3 · Confidence: 1_
