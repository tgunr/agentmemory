---
type: CommandRun
title: Search for PHP session files containing specific user
description: Remote SSH command to inspect session data on 10.1.2.1
resource: agentmemory://observation/obs_mxotljey_f0e0e4f1de3a
tags: ["PHP sessions", "session hijacking investigation", "SSH remote command execution", "data encryption", "commandrun"]
timestamp: 2026-12-15T14:52:09.226503+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

The command used grep and sed via SSH to locate and inspect PHP session files associated with a specific admin user. The investigation confirmed the existence of several session files containing encrypted data strings.

## Facts
- Searched /var/lib/php/sessions/ for the string 'cc_admin_user'
- Identified session files: sess_22ekpm7m1v422k679ljefhrfb1 and sess_m5sf11679gkq6jq8992589lpj0
- Inspected sess_c02299efc7573701a1d4b1ecfe1f4cf2 and sess_e5086ce2a01e29e8898c7b1644f2b8c7
- Session data contains encrypted content (masked during output)

## Concepts
- PHP sessions
- session hijacking investigation
- SSH remote command execution
- data encryption

## Files
- `/var/lib/php/sessions/sess_22ekpm7m1v422k679ljefhrfb1`
- `/var/lib/php/sessions/sess_m5sf11679gkq6jq8992589lpj0`
- `/var/lib/php/sessions/sess_c02299efc7573701a1d4b1ecfe1f4cf2`
- `/var/lib/php/sessions/sess_e5086ce2a01e29e8898c7b1644f2b8c7`

_Importance: 5 · Confidence: 1_
