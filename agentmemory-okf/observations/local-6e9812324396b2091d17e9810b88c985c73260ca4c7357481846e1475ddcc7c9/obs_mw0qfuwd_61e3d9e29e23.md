---
type: discovery
title: VOIP PBX skill for Asterisk/FreePBX with voip.ms SIP trunks
description: Skill reference v1.0.1 covering FreePBX 17 / Asterisk 22 setup, DIDs, and a port-forward-free voip.ms trunk design.
resource: agentmemory://observation/obs_mw0qfuwd_61e3d9e29e23
tags: ["Asterisk PBX", "FreePBX 17", "PJSIP trunk", "voip.ms SIP trunk", "DID routing", "SIP registration sub-account", "NAT without port forwarding", "Debian 12", "discovery"]
timestamp: 2026-11-03T13:37:34.761120+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 4
confidence: 1
---
# Summary

The agent loaded the voip-pbx skill to get guidance on deploying an Asterisk/FreePBX PBX with a voip.ms SIP trunk. The key architectural insight is that inbound calls can work without port forwarding by using a voip.ms sub-account and NAT registration. This reference will guide subsequent provisioning and carrier configuration steps.

## Facts
- Skill name voip-pbx, version 1.0.1, author Hermes Agent, license MIT; description: set up Asterisk/FreePBX with voip.ms SIP trunks.
- Tags: voip, asterisk, freepbx, sip, voip.ms, telephony, did, trunk, debian; related skills: network-infrastructure and service-debugging.
- Targets Asterisk 22, FreePBX 17 on Debian 12; FreePBX 17 requires at least 4 GB RAM, 2 vCPU is acceptable, install takes about 45 minutes.
- No port forwarding is needed for inbound calls: create a voip.ms sub-account as a SIP registration identity, register a PJSIP trunk to it, and point the DID at routing = account:<mainaccountid>_<subaccountname>.
- voip.ms API uses api_username equal to the account email, so the API password alone cannot authenticate; confirm account email before touching the carrier account.
- Ordering a replacement DID before cancelling the old one is safe; only the new setup fee applies, about $0.40 per-minute plan or $0.85 flat, monthly prorated, no cancellation penalty.
- Procedure: verify the target VM with sudo qm list by MAC/DHCP and OS/RAM/disk; install FreePBX 17 via official Sangoma Debian 12 script under tmux; complete first-run OOBE over HTTP; configure carrier sub-account, DID search/order/routing/POP via scripts/voipms.py; set up PJSIP trunk, extensions, inbound route (DID to ring group or extensions), and outbound route with 10/11-digit US and international patterns; verify trunk shows Registered and test inbound and outbound calls.

## Concepts
- Asterisk PBX
- FreePBX 17
- PJSIP trunk
- voip.ms SIP trunk
- DID routing
- SIP registration sub-account
- NAT without port forwarding
- Debian 12

## Files
- `references/deployment.md`
- `references/freepbx-debian-install.md`
- `references/voipms-api.md`
- `scripts/voipms.py`

_Importance: 4 · Confidence: 1_
