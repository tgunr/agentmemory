---
type: CommandRun
title: Audit python3-cryptography and openssl dependencies
description: Investigating package versioning and dependency impact on PVE host
resource: agentmemory://observation/obs_mvsbzlla_a19ea327d5fc
tags: ["apt reverse dependencies", "debian bookworm", "python dependency management", "package versioning", "commandrun"]
timestamp: 2026-10-28T16:30:52.168142+00:00
source: agentmemory
session_id: local-03df3b8fbea0cd363df33aa504e53e0f929b740c314800b2ba1abab0d9be7856
importance: 5
confidence: 1
---
# Summary

The command performed a dependency audit on the remote Proxmox host to identify which packages rely on cryptography and openssl. This helps assess the impact of potential library upgrades and confirms the current repository configuration.

## Facts
- Reverse dependencies for python3-cryptography include python3-paramiko, ansible-core, and python3-samba.
- Reverse dependencies for python3-openssl include python3-cryptography, python3-acme, and python3-josepy.
- Available python3-cryptography versions: 38.0.4-3+deb12u1 (main) and 38.0.4-3~deb12u1 (security).
- APT sources include bookworm main, bookworm-security, and bookworm-backports.
- apt-daily and apt-daily-upgrade timers are active.

## Concepts
- apt reverse dependencies
- debian bookworm
- python dependency management
- package versioning

## Files
- `/etc/apt/sources.list`

_Importance: 5 · Confidence: 1_
