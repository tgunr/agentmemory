---
type: Observation
title: Loaded network-infrastructure skill for MikroTik NAT and firewall guidance
description: skill_view returned the v1.3.0 networking playbook covering RouterOS, nftables, and SMB connectivity
resource: agentmemory://observation/obs_mx8zuv9q_a3a560a54317
tags: ["MikroTik RouterOS", "dst-nat", "src-nat masquerade", "hairpin NAT", "firewall filter rule ordering", "nftables host firewall", "SMB connectivity troubleshooting", "observation"]
timestamp: 2026-12-04T13:03:03.374959+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 3
confidence: 1
---
# Summary

The agent loaded the network-infrastructure skill and received its RouterOS NAT/firewall procedure. The guidance is important because WAN-exposed services need correct NAT and forward-rule placement, and hairpin verification requires an additional masquerade rule.

## Facts
- Skill name is network-infrastructure, version 1.3.0, authored by Hermes Agent, with tags including mikrotik, routeros, firewall, nat, port-forward, nftables, samba, smb, connectivity, and tcpdump.
- The skill covers MikroTik RouterOS port forwarding, firewall rules, hairpin NAT, WAN service exposure, nftables host-firewall debugging on the PVE/Debian server, and Mac SMB/dedicated-link connectivity failures.
- MikroTik SSH access uses the alias ssh mikrotik defined in ~/.ssh/config.
- WAN-exposed services require at least a dst-nat rule plus a forward accept rule; hairpin NAT is needed when LAN clients must reach the service by public IP.
- The dst-nat rule uses chain=dstnat action=dst-nat with to-addresses, to-ports, protocol=tcp, in-interface=ether1, dst-address, dst-port, and a comment.
- The forward accept must be inserted with place-before above the final WAN drop rule; if the drop rule is rule 12, use place-before=12. Appending after the drop leaves the rule as dead code.
- Hairpin NAT requires both dst-nat and src-nat masquerade; the masquerade rule uses chain=srcnat action=masquerade with src-address=LAN_SUBNET and dst-address=INTERNAL_IP.
- Without masquerade the internal server replies directly to the LAN client with source INTERNAL_IP while the client sent to WAN_IP, causing rejection; masquerade rewrites the source so the router un-NATs back to the LAN client.
- A forward filter for hairpin may be needed if restrictive in-interface=ether1 rules affect LAN-originating hairpin traffic.

## Concepts
- MikroTik RouterOS
- dst-nat
- src-nat masquerade
- hairpin NAT
- firewall filter rule ordering
- nftables host firewall
- SMB connectivity troubleshooting

_Importance: 3 · Confidence: 1_
