---
type: CommandRun
title: Dry run: restore Debian Bookworm crypto stack
description: SSH command to verify downgrading python3-openssl and python3-cryptography
resource: agentmemory://observation/obs_mvsbzvuu_187320c5e29d
tags: ["package downgrade", "Debian Bookworm", "python3-cryptography", "apt-get dry run", "commandrun"]
timestamp: 2026-10-28T16:31:05.473435+00:00
source: agentmemory
session_id: local-03df3b8fbea0cd363df33aa504e53e0f929b740c314800b2ba1abab0d9be7856
importance: 6
confidence: 1
---
# Summary

The user executed a dry run of an apt-get command via SSH to validate the rollback of Python cryptography packages to specific Debian Bookworm versions. The dry run was successful, confirming that the requested downgrades are possible without breaking dependencies.

## Facts
- Targeting pve.root host via SSH
- Target versions: python3-openssl=23.0.0-1 and python3-cryptography=38.0.4-3+deb12u1
- Dry run confirms 2 packages will be downgraded from higher versions to Debian 12 (oldstable) versions
- Current versions are 100:26.4.0-1 (openssl) and 100:50.0.2-1 (cryptography)

## Concepts
- package downgrade
- Debian Bookworm
- python3-cryptography
- apt-get dry run

_Importance: 6 · Confidence: 1_
