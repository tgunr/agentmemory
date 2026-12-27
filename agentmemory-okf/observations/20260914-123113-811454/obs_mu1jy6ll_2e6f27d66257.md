---
type: CommandRun
title: Checked Hermes agent processes on pve.local
description: SSH query of two Python processes (PIDs 846474, 849087)
resource: agentmemory://observation/obs_mu1jy6ll_2e6f27d66257
tags: ["Hermes agent", "process monitoring", "SSH session token", "hermes serve --isolated", "commandrun"]
timestamp: 2026-09-14T18:04:13.922327+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 4
confidence: 1
---
# Summary

An SSH command to pve.local inspected two long-running Hermes agent Python processes. One is launched via hermes_cli.main (child of a user session), the other is the isolated hermes serve daemon (child of init) using an SSH session token file and owner nonce, indicating local agent infrastructure for remote desktop/SSH access.

## Facts
- PID 846474: /home/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main serve --host 127.0.0.1 --port 0, PPID 2280513, user davec, state Sl+, etime 27:02
- PID 849087: /home/davec/.hermes/hermes-agent/hermes serve --isolated --host 127.0.0.1 --port 0 --ssh-session-token-file /home/davec/.hermes/desktop-ssh/af691c5088302e98d274d0b3ea4f8590/a8b0471f2c38b14a.token --ssh-owner-nonce a8b0471f2c38b14a, PPID 1, user davec, state Sl, etime 26:53
- Both processes run on host 127.0.0.1 with port 0 (dynamic); command exit code 0, no error

## Concepts
- Hermes agent
- process monitoring
- SSH session token
- hermes serve --isolated

## Files
- `/home/davec/.hermes/hermes-agent/venv/bin/python`
- `/home/davec/.hermes/hermes-agent/hermes`
- `/home/davec/.hermes/desktop-ssh/af691c5088302e98d274d0b3ea4f8590/a8b0471f2c38b14a.token`

_Importance: 4 · Confidence: 1_
