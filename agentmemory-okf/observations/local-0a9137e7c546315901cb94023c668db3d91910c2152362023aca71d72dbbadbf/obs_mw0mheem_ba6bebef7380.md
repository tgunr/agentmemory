---
type: CommandRun
title: Deleted PJSIP expiration record and restarted Asterisk on remote PBX
description: SSH to root@192.168.88.230, MySQL delete, fwconsole reload/restart, verification
resource: agentmemory://observation/obs_mw0mheem_ba6bebef7380
tags: ["Asterisk PJSIP", "fwconsole", "SIP trunk registration", "MySQL database", "commandrun"]
timestamp: 2026-11-03T11:46:48.231312+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 5
confidence: 1
---
# Summary

An SSH command removed a PJSIP expiration row (id=1) from the asterisk database on the remote PBX, then reloaded and restarted Asterisk via fwconsole. Post-restart checks showed no PJSIP registrations and no endpoint voipms, with no PJSIP errors or warnings in the Asterisk full log, indicating the cleanup completed without errors.

## Facts
- Target host: 192.168.88.230, user root, via SSH (ED25519 host key added)
- MySQL command: delete from pjsip where id=1 and keyword="expiration" on database asterisk
- fwconsole reload and fwconsole restart executed; UCP Node Server PID 217421 started; Queues Pro not licensed warning
- Verification: pjsip show registrations returned "No objects found"; pjsip show endpoint voipms returned empty
- No pjsip error/warn lines found in /var/log/asterisk/full (tail -5 empty)
- Exit code 0, no error

## Concepts
- Asterisk PJSIP
- fwconsole
- SIP trunk registration
- MySQL database

## Files
- `/var/log/asterisk/full`

_Importance: 5 · Confidence: 1_
