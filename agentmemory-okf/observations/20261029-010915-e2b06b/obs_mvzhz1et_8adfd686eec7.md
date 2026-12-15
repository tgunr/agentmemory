---
type: CommandRun
title: Remote password reset for Docmost user
description: Executing password update via shell script on remote host
resource: agentmemory://observation/obs_mvzhz1et_8adfd686eec7
tags: ["bcrypt hashing", "PostgreSQL update", "Podman container execution", "Remote command execution", "password reset", "commandrun"]
timestamp: 2026-11-02T16:52:46.943877+00:00
source: agentmemory
session_id: 20261029_010915_e2b06b
importance: 6
confidence: 1
---
# Summary

A shell script was created and remotely executed to reset the password for a specific user in a Docmost installation. The process involved generating a random password, hashing it using the application's existing Node.js environment, and applying the update to the PostgreSQL database via Podman.

## Facts
- Generated a 16-character random password: jB6VmJapHavkA0yd
- Used bcrypt (cost 12) via podman container node instance for hashing
- Updated password for user davec@mac.com in docmost_db_1 PostgreSQL database
- Verified hash length and prefix via psql
- Script was deployed to pve.local via scp and executed remotely

## Concepts
- bcrypt hashing
- PostgreSQL update
- Podman container execution
- Remote command execution
- password reset

## Files
- `/tmp/pwreset.sh`

_Importance: 6 · Confidence: 1_
