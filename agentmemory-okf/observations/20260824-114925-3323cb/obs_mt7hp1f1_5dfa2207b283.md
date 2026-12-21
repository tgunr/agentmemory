---
type: CommandRun
title: Checked screensharing processes and port 5900 listeners
description: Diagnostic shell command run via mcp__desktop_commander__start_process (PID 99975, /bin/zsh, 30s timeout)
resource: agentmemory://observation/obs_mt7hp1f1_5dfa2207b283
tags: ["screen sharing", "VNC", "port 5900", "lsof", "pgrep", "netstat", "系统诊断", "commandrun"]
timestamp: 2026-08-24T17:08:02.796080+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 2
confidence: 1
---
# Summary

A diagnostic command was launched to determine whether screen sharing is running on the host. It checked for processes matching "screensharing" and for any listener on TCP port 5900 (the standard VNC port). Both checks returned empty, meaning no screen sharing service is currently active; the only noise was an lsof warning about an inaccessible Time Machine smbfs mount.

## Facts
- Ran pgrep -lf screensharing; no matching processes found
- Ran lsof -nP -iTCP:5900 -sTCP:LISTEN; no listeners found, only an smbfs stat warning for /Volumes/.timemachine/SAMBA._smb._tcp.local.
- Ran netstat -an | grep -E '\.5900 '; no output
- Indicates no screen sharing / VNC service is active on port 5900

## Concepts
- screen sharing
- VNC
- port 5900
- lsof
- pgrep
- netstat
- 系统诊断

_Importance: 2 · Confidence: 1_
