---
type: CommandRun
title: Remote command execution failure on pve.local
description: Attempting to list and inspect hermes cron commands via SSH
resource: agentmemory://observation/obs_mu9oexif_e221fa01eecd
tags: ["remote command execution", "SSH", "PATH environment variable", "hermes CLI", "commandrun"]
timestamp: 2026-09-20T10:31:23.172340+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

The agent attempted to check the availability and help documentation for the 'hermes' CLI tool on a remote Proxmox/PVE node. The execution failed because the 'hermes' binary is not in the remote user's PATH or is not installed.

## Facts
- Command 'hermes' is not found in the remote shell environment on pve.local
- The exit code was 0 despite the 'command not found' error from zsh
- Target host: pve.local

## Concepts
- remote command execution
- SSH
- PATH environment variable
- hermes CLI

_Importance: 5 · Confidence: 1_
