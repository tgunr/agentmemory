---
type: CommandRun
title: Inspect node process via SSH
description: Ran ps, ls, and cmdline read on root@10.1.2.1 for PID 11532
resource: agentmemory://observation/obs_mx8zmwte_00ff31894110
tags: ["process inspection", "SSH remote command execution", "Node.js server", "/proc filesystem", "commandrun"]
timestamp: 2026-12-04T12:56:52.130192+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 3
confidence: 1
---
# Summary

A terminal command was executed over SSH to inspect process 11532 on host 10.1.2.1. The output shows it is a Node.js server.js process owned by user davec, running from /home/davec/apple-music-add-all since November 21. The command returned exit code 0 with no errors.

## Facts
- SSH target: root@10.1.2.1
- PID 11532 is /usr/bin/node server.js owned by davec (PPID 9278), started Nov21
- Process cwd symlink: /proc/11532/cwd -> /home/davec/apple-music-add-all
- Command completed successfully with exit_code 0

## Concepts
- process inspection
- SSH remote command execution
- Node.js server
- /proc filesystem

## Files
- `/proc/11532/cwd`

_Importance: 3 · Confidence: 1_
