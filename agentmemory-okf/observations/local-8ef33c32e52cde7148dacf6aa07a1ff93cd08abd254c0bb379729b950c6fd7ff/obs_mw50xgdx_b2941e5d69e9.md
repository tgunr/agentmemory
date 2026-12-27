---
type: CommandRun
title: Remote post-boot health check passes all 54 tests on pve.local
description: SSH execution of /usr/local/sbin/post-boot-check.sh via terminal
resource: agentmemory://observation/obs_mw50xgdx_b2941e5d69e9
tags: ["post-boot health check", "service monitoring", "SSH remote command execution", "commandrun"]
timestamp: 2026-11-06T13:42:16.625407+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

A remote post-boot health check script was executed via SSH on pve.local using the terminal tool. All 54 checks passed, including HTTP service endpoints and hardware/config guards, with zero failures and a clean exit code of 0.

## Facts
- Command: ssh pve.local 'sudo /usr/local/sbin/post-boot-check.sh 2>&1 | tail -12' 2>&1
- Exit code: 0, no error
- HTTP checks passed: docmost:4000 (200), kb-wiki:3003 (200), redmine:3000 (302), qdrant:6333 (200), vert:3002 (200), open-webui:8080 (200)
- Hardware/config guards passed: wifi modules blacklisted, pve hosts entry, zpool cache file exists
- Result: 54 passed, 0 failed

## Concepts
- post-boot health check
- service monitoring
- SSH remote command execution

## Files
- `/usr/local/sbin/post-boot-check.sh`

_Importance: 5 · Confidence: 1_
