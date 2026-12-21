---
type: CommandRun
title: Configured Asterisk call recording via remote MySQL and SSH
description: SSH to root@192.168.88.230, modified asterisk.callrecording_module, reloaded FreePBX, verified AMPUSER recording keys
resource: agentmemory://observation/obs_mw0qe2hs_832ebb9fb095
tags: ["Asterisk FreePBX call recording", "MySQL callrecording_module", "AMPUSER database keys", "fwconsole reload", "SQL DELETE without WHERE", "commandrun"]
timestamp: 2026-11-03T13:36:11.291678+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 5
confidence: 1
---
# Summary

An SSH command was run against a remote Asterisk/FreePBX server to reset call recording module settings in the MySQL asterisk database, inserting recording rules for extensions 100, 101, and 7269991835, then reloading the system and confirming the AMPUSER recording database keys were populated correctly. The command was auto-approved despite containing a destructive DELETE without WHERE.

## Facts
- Connected via SSH to root@192.168.88.230; ED25519 host key added to known_hosts
- Executed MySQL on database 'asterisk': DELETE FROM callrecording_module (no WHERE clause), then INSERT recording rules for extensions 100, 101, and 7269991835 with callrecording=yes
- Ran fwconsole reload (silenced) and verified recording settings via asterisk -rx database show AMPUSER/100/recording and AMPUSER/101/recording
- Extension 100 recording shows priority=10, in/external=dontcare, in/internal=dontcare, ondemand=disabled, out/external=dontcare, out/internal=dontcare (7 results)
- Extension 101 recording shows in/external=dontcare, in/internal=dontcare (output truncated at head -3)
- Exit code 0; command was flagged for SQL DELETE without WHERE and auto-approved by smart approval

## Concepts
- Asterisk FreePBX call recording
- MySQL callrecording_module
- AMPUSER database keys
- fwconsole reload
- SQL DELETE without WHERE

## Files
- `asterisk.callrecording_module`

_Importance: 5 · Confidence: 1_
