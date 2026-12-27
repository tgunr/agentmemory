---
type: CommandRun
title: SSH port 8443 listener check on remote host
description: Verified what service listens on 127.0.0.1:8443 via root@10.1.2.1
resource: agentmemory://observation/obs_mx8zmh9q_80abb2b283b0
tags: ["port listener inspection", "systemd service discovery", "ssh remote diagnostics", "commandrun"]
timestamp: 2026-12-04T12:56:31.982705+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command was run to identify the process owning port 8443 on a remote host. The only listener is a userspace process named "MainThread" (PID 11532) bound to 127.0.0.1:8443, and no corresponding systemd service was found under the searched names.

## Facts
- Command executed over SSH as root@10.1.2.1 with 120s timeout
- ss output shows process "MainThread" (pid=11532, fd=21) listening on 127.0.0.1:8443
- Port 8443 is bound to localhost only (0.0.0.0:* is the foreign address, meaning local connections only)
- No systemd services matched patterns: apple, music, navi, or 8443
- Command exited with code 0 and no error

## Concepts
- port listener inspection
- systemd service discovery
- ssh remote diagnostics

## Files
- `none`

_Importance: 5 · Confidence: 1_
