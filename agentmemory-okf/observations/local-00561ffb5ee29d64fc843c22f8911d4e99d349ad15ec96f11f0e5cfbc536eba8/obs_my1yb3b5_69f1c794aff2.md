---
type: CommandRun
title: Inspected Hermes config auth and running processes
description: Dashboard basic auth is configured for admin; expected webapp link artifacts are absent
resource: agentmemory://observation/obs_my1yb3b5_69f1c794aff2
tags: ["Hermes dashboard auth", "basic auth", "scrypt password hash", "webapp link", "process inspection", "commandrun"]
timestamp: 2026-12-24T19:25:00.161008+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 5
confidence: 1
---
# Summary

Ran configuration and process inspection commands to locate webapp/dashboard authentication and running services. Found dashboard basic auth configured for admin with an empty plaintext password plus a scrypt hash, while the expected webapp link files were missing. The process list confirms Hermes components are running, though the captured output was truncated.

## Facts
- /home/davec/.hermes/config.yaml contains dashboard.basic_auth with username 'admin', an empty password, and a scrypt password_hash.
- The config also has a webapp section near line 1265 and multiple use_gateway: true entries.
- /home/davec/.hermes/webapp/webapp and /home/davec/.hermes/webapp/webapp-link_t_33aba450.txt do not exist.
- Process inspection showed Hermes-related Python processes, including plugin_host_child and hermes_kernel_runner; output was truncated.
- The command completed successfully with no error.

## Concepts
- Hermes dashboard auth
- basic auth
- scrypt password hash
- webapp link
- process inspection

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
