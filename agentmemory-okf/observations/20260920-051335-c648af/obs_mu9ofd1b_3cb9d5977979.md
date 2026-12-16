---
type: CommandRun
title: Locate hermes binary on remote host
description: SSH command to find hermes executable on pve.local
resource: agentmemory://observation/obs_mu9ofd1b_3cb9d5977979
tags: ["remote execution", "binary path discovery", "SSH", "commandrun"]
timestamp: 2026-09-20T10:31:43.291282+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 4
confidence: 1
---
# Summary

Executed an SSH command to locate the hermes binary on the remote Proxmox node. The search confirmed the file exists in a specific hidden directory but is not globally accessible in the PATH.

## Facts
- The binary is located at /home/davec/.hermes/hermes-agent/hermes on the remote host
- The command 'which -a hermes' returned no results, meaning it is not in the remote user's PATH
- Remote host: pve.local

## Concepts
- remote execution
- binary path discovery
- SSH

## Files
- `/home/davec/.hermes/hermes-agent/hermes`

_Importance: 4 · Confidence: 1_
