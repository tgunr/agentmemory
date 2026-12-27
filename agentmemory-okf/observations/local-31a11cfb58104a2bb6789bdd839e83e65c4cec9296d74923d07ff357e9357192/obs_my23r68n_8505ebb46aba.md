---
type: CommandRun
title: Count protected directories in iTunes Music library
description: SSH remote execution on pve.local
resource: agentmemory://observation/obs_my23r68n_8505ebb46aba
tags: ["extended attributes", "getfattr", "user.protected", "SSH", "directory inventory", "commandrun"]
timestamp: 2026-12-24T21:57:28.535385+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A terminal command was run over SSH to count directories in the iTunes Music library that have the user.protected extended attribute set. The result shows 168 out of 209 directories are protected, indicating most directories carry this attribute. The command completed successfully with exit code 0.

## Facts
- 168 directories have the user.protected extended attribute set
- 209 total directories exist under /alpha/media/itunes/Music
- Command executed via SSH as root on pve.local
- Exit code 0, duration 644ms

## Concepts
- extended attributes
- getfattr
- user.protected
- SSH
- directory inventory

## Files
- `/alpha/media/itunes/Music`

_Importance: 5 · Confidence: 1_
