---
type: CommandRun
title: Configure FreePBX Voicemail Options via SSH
description: Remote execution of PHP script to update mailbox settings
resource: agentmemory://observation/obs_mw0q8lyl_e30c551742a0
tags: ["FreePBX", "Asterisk voicemail configuration", "Voicemail mailbox options", "remote command execution", "commandrun"]
timestamp: 2026-11-03T13:31:56.585495+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 6
confidence: 1
---
# Summary

The agent remotely executed a PHP script on the FreePBX server to modify voicemail mailbox options. The script set attachment, saycid, and envelope flags while ensuring messages are not automatically deleted. Changes were verified in the configuration file and applied via asterisk reload.

## Facts
- Target host: 192.168.88.230
- Mailboxes updated: 100 and 101
- Enabled options: attach=yes, saycid=yes, envelope=yes, delete=no
- Asterisk voicemail module was reloaded after changes
- Confirmed via grep of /etc/asterisk/voicemail.conf

## Concepts
- FreePBX
- Asterisk voicemail configuration
- Voicemail mailbox options
- remote command execution

## Files
- `/etc/asterisk/voicemail.conf`
- `/tmp/vmopts.php`

_Importance: 6 · Confidence: 1_
