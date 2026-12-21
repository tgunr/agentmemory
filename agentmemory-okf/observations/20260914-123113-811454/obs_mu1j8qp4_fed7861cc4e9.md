---
type: Error
title: Blocked: stop Hermes services on pve.local
description: Command timed out awaiting user consent; no action was taken
resource: agentmemory://observation/obs_mu1j8qp4_fed7861cc4e9
tags: ["systemd user services", "SSH remote administration", "user consent / command blocked", "SQLite WAL/SHM file handles", "lsof deleted open files", "service stop playbook", "error"]
timestamp: 2026-09-14T17:44:26.914150+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 6
confidence: 1
---
# Summary

The agent attempted a remote SSH command on pve.local to stop the hermes-gateway and hermes-dashboard user services for davec and then inspect lsof for lingering SQLite WAL/SHM file handles. The command was blocked after timing out without user consent, so neither the service stops nor the lsof check executed. The agent must not retry and should wait for explicit user approval before any further destructive or irreversible action.

## Facts
- Attempted via ssh pve.local to run systemctl --user stop for hermes-gateway and hermes-dashboard as user davec (XDG_RUNTIME_DIR=/run/user/$(id -u davec)).
- Command included a sleep 4 and then: sudo lsof +L1 | grep -E "state\.db|\.db-wal|\.db-shm|retired-wal" to check for deleted-but-open SQLite files.
- Result: BLOCKED — command timed out without user response; exit_code -1 and empty stdout.
- System instructions state the user has NOT consented; do not retry, rephrase, or pursue the same outcome via another command.
- Workflow must halt until the user responds; silence is not consent.

## Concepts
- systemd user services
- SSH remote administration
- user consent / command blocked
- SQLite WAL/SHM file handles
- lsof deleted open files
- service stop playbook

## Files
- `state.db`
- `*.db-wal`
- `*.db-shm`
- `retired-wal`

_Importance: 6 · Confidence: 1_
