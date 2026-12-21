---
type: CommandRun
title: Verified FreePBX firewall/sipsettings modules and fail2ban
description: Remote diagnostic on 192.168.88.230 via SSH
resource: agentmemory://observation/obs_mw0rxg1o_f0f16a729414
tags: ["FreePBX modules", "fail2ban", "iptables INPUT rules", "Asterisk SIP port 5060", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-11-03T14:19:14.936910+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 4
confidence: 1
---
# Summary

A remote SSH diagnostic on 192.168.88.230 checked FreePBX modules, iptables INPUT rules, fail2ban status, and the Asterisk SIP port. Firewall and sipsettings modules are enabled, fail2ban is active with iptables jail chains, and Asterisk is listening on UDP 5060. This confirms the basic firewall and SIP listener state on the remote server.

## Facts
- FreePBX module firewall version 17.0.1.35 is Enabled, licensed AGPLv3+, vendor Sangoma.
- FreePBX module sipsettings version 17.0.6.10 is Enabled, licensed AGPLv3+, vendor Sangoma.
- iptables INPUT policy is ACCEPT and includes fail2ban chains: recidive, BadBots for ports 80 and 443, FTP for port 21, apache-auth, and SSH for port 22.
- The fail2ban service is active.
- Asterisk process pid 216921 with fd 20 is listening on UDP 0.0.0.0:5060; no separate chan_sip/pjsip module output was shown.
- The SSH command exited with code 0 and reported that the ED25519 host key for 192.168.88.230 was added to known_hosts.

## Concepts
- FreePBX modules
- fail2ban
- iptables INPUT rules
- Asterisk SIP port 5060
- SSH remote diagnostics

_Importance: 4 · Confidence: 1_
