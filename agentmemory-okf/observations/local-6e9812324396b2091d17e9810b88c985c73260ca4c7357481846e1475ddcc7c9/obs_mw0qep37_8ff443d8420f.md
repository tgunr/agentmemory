---
type: CommandRun
title: Set Asterisk AMPUSER recording flags for users 100/101
description: Remote SSH to 192.168.88.230: enabled all in/out recording modes for two extension users and verified persistence after FreePBX reload
resource: agentmemory://observation/obs_mw0qep37_8ff443d8420f
tags: ["Asterisk AMPUSER", "Asterisk astdb database", "FreePBX fwconsole reload", "call recording configuration", "SSH remote command execution", "commandrun"]
timestamp: 2026-11-03T13:36:40.573107+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 6
confidence: 1
---
# Summary

Remote configuration was applied to enable recording for both internal and external inbound/outbound calls for extensions 100 and 101. The Asterisk database was updated eight times and then the FreePBX/FreePBX web GUI reload was performed. Verification showed the values persisted after reload, so the setting is stable.

## Facts
- Ran SSH command as root to Asterisk/FreePBX host 192.168.88.230
- Set AMPUSER/100 and AMPUSER/101 recording/in/external, recording/in/internal, recording/out/external, and recording/out/internal all to yes
- 8 database entries updated successfully (8 lines from sort/uniq)
- After running fwconsole reload, all four AMPUSER/100/recording paths still returned yes, confirming persistence
- Command exited with code 0

## Concepts
- Asterisk AMPUSER
- Asterisk astdb database
- FreePBX fwconsole reload
- call recording configuration
- SSH remote command execution

_Importance: 6 · Confidence: 1_
