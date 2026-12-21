---
type: CommandRun
title: Remote SIP log analysis via SSH on Asterisk server
description: SSH to 192.168.88.230 to inspect recent SIP response codes
resource: agentmemory://observation/obs_mw0vop2u_f6e7780d5226
tags: ["Asterisk PBX", "SIP protocol", "VoIP log analysis", "SSH remote execution", "commandrun"]
timestamp: 2026-11-03T16:04:25.199385+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 5
confidence: 1
---
# Summary

Ran a remote diagnostic command over SSH to extract the most recent SIP response codes from the Asterisk full log. The output reveals a mix of client errors (401, 403, 404), server errors (503), provisional (100 Trying), and success (200 OK) responses, useful for troubleshooting VoIP call failures or registration issues on the Asterisk PBX.

## Facts
- Connected via SSH as root to 192.168.88.230 (ED25519 host key added)
- Command: grep SIP/2.0 status codes in /var/log/asterisk/full, tail -10, cut -c1-140
- Last 10 SIP responses: 403 Forbidden, 401 Unauthorized, 403 Forbidden, 404 Not Found, 401 Unauthorized, 403 Forbidden, 401 Unauthorized, 100 Trying, 503 Service Unavailable, 200 OK
- Exit code 0, no errors

## Concepts
- Asterisk PBX
- SIP protocol
- VoIP log analysis
- SSH remote execution

## Files
- `/var/log/asterisk/full`

_Importance: 5 · Confidence: 1_
