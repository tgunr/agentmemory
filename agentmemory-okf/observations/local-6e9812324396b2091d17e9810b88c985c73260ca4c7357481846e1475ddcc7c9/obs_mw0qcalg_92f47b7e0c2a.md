---
type: CommandRun
title: Remote Asterisk dialplan read via SSH
description: SSH to root@192.168.88.230 reading /etc/asterisk/extensions_additional.conf lines 1218-1245
resource: agentmemory://observation/obs_mw0qcalg_92f47b7e0c2a
tags: ["Asterisk dialplan", "extensions_additional.conf", "DID routing", "IVR", "remote SSH config read", "commandrun"]
timestamp: 2026-11-03T13:34:48.479275+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 4
confidence: 1
---
# Summary

An SSH command was run to inspect lines 1218-1245 of the remote Asterisk configuration file, revealing the tail of DID extension 7269991835 (ext-did-0002) and the beginning of the [ivr-1] main IVR context. The observed dialplan logic covers caller ID handling, reverse charge rejection, CRM integration via AGI, and routing to timeconditions, which matters for understanding inbound call flow on this PBX.

## Facts
- SSH connected to root@192.168.88.230 (ED25519 host key added)
- Read lines 1218-1245 of /etc/asterisk/extensions_additional.conf via sed
- Output includes end of [ext-did-0002] for DID 7269991835 with reverse-charge rejection, caller ID preservation settings, CRM direction INBOUND, CRM AGI call, and Goto to timeconditions
- Output includes start of [ivr-1] main context with fax and s extension handling
- Exit code 0, no error

## Concepts
- Asterisk dialplan
- extensions_additional.conf
- DID routing
- IVR
- remote SSH config read

## Files
- `/etc/asterisk/extensions_additional.conf`

_Importance: 4 · Confidence: 1_
