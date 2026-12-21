---
type: CommandRun
title: Configured Asterisk PJSIP PAI settings and originated test call
description: SSH to root@192.168.88.230, updated asterisk.pjsip table, reloaded FreePBX, placed test call
resource: agentmemory://observation/obs_mw0vvbnc_d5c52e5b8b26
tags: ["Asterisk PJSIP", "P-Asserted-Identity", "FreePBX fwconsole reload", "SIP trunking", "channel originate", "commandrun"]
timestamp: 2026-11-03T16:09:34.387944+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 5
confidence: 1
---
# Summary

SSHed into a remote Asterisk/FreePBX server at 192.168.88.230 and modified the asterisk.pjsip database table to enable P-Asserted-Identity (sendrpid=pai, trustrpid=yes) for id=1. After reloading FreePBX with fwconsole reload, a test call was originated to Local/19364420811@from-internal using the Wait application, and Asterisk full logs were filtered for SIP provisional/final responses and P-Asserted-Identity headers to verify the configuration.

## Facts
- Connected via SSH to root@192.168.88.230 (ED25519 host key added)
- Inserted/updated pjsip rows: id=1 keyword=sendrpid data=pai flags=1
- Inserted/updated pjsip rows: id=1 keyword=trustrpid data=yes flags=1
- Ran fwconsole reload after database changes
- Originated Asterisk channel: Local/19364420811@from-internal application Wait 10
- Waited 16 seconds, then grepped /var/log/asterisk/full for SIP 100/180/183/200/403/503 responses and P-Asserted headers
- Exit code 0; only output was SSH known_hosts warning

## Concepts
- Asterisk PJSIP
- P-Asserted-Identity
- FreePBX fwconsole reload
- SIP trunking
- channel originate

## Files
- `/var/log/asterisk/full`

_Importance: 5 · Confidence: 1_
