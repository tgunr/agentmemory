---
type: CommandRun
title: Inspect Samba logs for user 'davec'
description: Remote execution via SSH on pve host
resource: agentmemory://observation/obs_mxlwh21u_36afa4815d65
tags: ["Samba logging", "Winbind GID allocation", "NT_STATUS_CONNECTION_RESET", "SMB authentication", "commandrun"]
timestamp: 2026-12-13T13:49:20.418125+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 5
confidence: 1
---
# Summary

The command investigated Samba logs across multiple host IPs to diagnose authentication issues for user 'davec'. While no specific password failures were found in the current day's grep, logs reveal Winbind GID allocation warnings and connection resets.

## Facts
- Checked /var/log/samba/log.* for authentication failures related to 'davec' on 2026/12/13.
- Detected NT_STATUS_CONNECTION_RESET in log.10.1.2.7.
- Found a warning in log.10.1.2.7.old regarding Winbind failing to allocate GIDs for BUILTIN\Users.
- Confirmed user 'davec' has a registered homes share at /home/davec.

## Concepts
- Samba logging
- Winbind GID allocation
- NT_STATUS_CONNECTION_RESET
- SMB authentication

## Files
- `/var/log/samba/log.10.1.2.7`
- `/var/log/samba/log.10.1.2.1`
- `/var/log/samba/log.10.1.2.176`
- `/var/log/samba/log.10.1.2.7.old`

_Importance: 5 · Confidence: 1_
