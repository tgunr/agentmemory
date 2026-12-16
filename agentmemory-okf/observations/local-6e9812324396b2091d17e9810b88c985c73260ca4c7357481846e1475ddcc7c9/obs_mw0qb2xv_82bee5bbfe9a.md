---
type: CommandRun
title: Remote inspection of Asterisk MySQL database and configuration
description: SSH command to audit SIP devices and configuration files
resource: agentmemory://observation/obs_mw0qb2xv_82bee5bbfe9a
tags: ["Asterisk PBX", "PJSIP", "MySQL database schema", "Telephony configuration", "commandrun"]
timestamp: 2026-11-03T13:33:51.901528+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 5
confidence: 1
---
# Summary

The command executed a series of remote MySQL queries and grep operations via SSH to inspect the Asterisk telephony configuration. It identified SIP-related tables, device definitions (using PJSIP), and searched for a specific secret/pattern in the system configuration files.

## Facts
- Target host: 192.168.88.230
- Asterisk database 'asterisk' contains tables 'sip' and 'sipsettings'
- Device ID 100 is configured as 'pjsip' for user 'Dave'
- Device ID 101 is configured as 'pjsip' for user 'Alan'
- The string '471523' was found in 1 occurrence within /etc/asterisk/voicemail.conf

## Concepts
- Asterisk PBX
- PJSIP
- MySQL database schema
- Telephony configuration

## Files
- `/etc/asterisk/voicemail.conf`

_Importance: 5 · Confidence: 1_
