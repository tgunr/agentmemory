---
type: CommandRun
title: Update Asterisk SIP credentials and call recording configuration
description: Remote execution via SSH to modify MySQL database and Asterisk configs
resource: agentmemory://observation/obs_mw0qbqf5_0d4262d11f17
tags: ["Asterisk SIP configuration", "PJSIP authentication", "MySQL database update", "Call recording configuration", "FreePBX fwconsole", "commandrun"]
timestamp: 2026-11-03T13:34:22.330307+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 6
confidence: 1
---
# Summary

The command executed a series of SQL updates to change SIP authentication passwords and re-configure call recording settings for a specific extension. It then reloaded the FreePBX/Asterisk framework and verified the changes against the configuration files to ensure consistency.

## Facts
- Updated sip table: ID 100 password set to '471523', ID 101 password set to '829164'
- Replaced callrecording_module entry for extension '7269991835' to enable recording
- Ran 'fwconsole reload' to apply configuration changes
- Verified PJSIP auth credentials via /etc/asterisk/pjsip.auth.conf

## Concepts
- Asterisk SIP configuration
- PJSIP authentication
- MySQL database update
- Call recording configuration
- FreePBX fwconsole

## Files
- `/etc/asterisk/pjsip.auth.conf`
- `/etc/asterisk/extensions_additional.conf`

_Importance: 6 · Confidence: 1_
