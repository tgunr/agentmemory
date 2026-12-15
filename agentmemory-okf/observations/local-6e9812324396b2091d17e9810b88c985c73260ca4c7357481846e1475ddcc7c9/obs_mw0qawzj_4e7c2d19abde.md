---
type: CommandRun
title: Update VoIP extensions via GraphQL and verify via SSH
description: Executing mutation to update PJSIP passwords for extensions 100 and 101
resource: agentmemory://observation/obs_mw0qawzj_4e7c2d19abde
tags: ["GraphQL mutation", "PJSIP", "FreePBX", "Asterisk endpoints", "VoIP provisioning", "commandrun"]
timestamp: 2026-11-03T13:33:44.186325+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 6
confidence: 1
---
# Summary

The agent successfully performed a GraphQL mutation to update PJSIP passwords for two VoIP extensions. After reloading the FreePBX configuration via SSH, the extensions were confirmed to be present in the Asterisk PJSIP stack, though they are currently in an unavailable state.

## Facts
- Used a Python script to call a GraphQL mutation `updateExtension` via the `fpbx` module.
- Updated extension 100 with password 471523 and extension 101 with password 829164.
- Executed `fwconsole reload` on the remote host 192.168.88.230 to apply changes.
- The Asterisk `pjsip show endpoints` command confirms extensions 100 and 101 exist but are currently 'Unavailable'.

## Concepts
- GraphQL mutation
- PJSIP
- FreePBX
- Asterisk endpoints
- VoIP provisioning

## Files
- `/tmp/voipboot`

_Importance: 6 · Confidence: 1_
