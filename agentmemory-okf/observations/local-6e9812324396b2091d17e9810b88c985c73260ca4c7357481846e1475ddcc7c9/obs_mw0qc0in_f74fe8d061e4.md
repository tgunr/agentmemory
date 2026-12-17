---
type: CommandRun
title: Read Asterisk extensions configuration
description: Remote inspection of /etc/asterisk/extensions_additional.conf via SSH
resource: agentmemory://observation/obs_mw0qc0in_f74fe8d061e4
tags: ["Asterisk Dialplan", "MixMonitor", "call recording policy", "extension context", "commandrun"]
timestamp: 2026-11-03T13:34:35.418622+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 4
confidence: 1
---
# Summary

Executed a remote sed command via SSH to inspect a specific range of the Asterisk dialplan configuration. This reveals the logic for handling call recording triggers and policies within the PBX system.

## Facts
- Target host: 192.168.88.230
- File inspected: /etc/asterisk/extensions_additional.conf (lines 826-870)
- Content contains Dialplan logic for 'exten => s' and 'exten => recordcheck'
- Logic handles recording policies: FORCE, YES, NO, NEVER
- Uses MixMonitor for call recording

## Concepts
- Asterisk Dialplan
- MixMonitor
- call recording policy
- extension context

## Files
- `/etc/asterisk/extensions_additional.conf`

_Importance: 4 · Confidence: 1_
