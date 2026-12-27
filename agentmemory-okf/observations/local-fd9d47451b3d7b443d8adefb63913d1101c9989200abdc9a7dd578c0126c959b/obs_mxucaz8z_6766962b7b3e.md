---
type: CommandRun
title: Disabled and stopped mcp-agentmemory systemd user service
description: Terminal command to disable service, check status, and find leftover child processes
resource: agentmemory://observation/obs_mxucaz8z_6766962b7b3e
tags: ["systemd user service", "process management", "commandrun"]
timestamp: 2026-12-19T11:34:40.115811+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command disabled and stopped the mcp-agentmemory systemd user service, removed its symlinks from default and multi-user targets, confirmed it is disabled and inactive, and listed leftover child processes still running including node and shell processes.

## Facts
- systemctl --user disable --now mcp-agentmemory succeeded
- Service is now disabled and inactive
- Removed symlinks from default.target.wants and multi-user.target.wants
- Leftover child processes found: PIDs 3119899, 3119996, 3120514, 3120515, 3149077
- Process names include iii:c:ag~841a6e, iii:e:ag~841a6e, sh, node-MainThread, bash
- Exit code 0, command auto-approved by smart approval

## Concepts
- systemd user service
- process management

## Files
- `/home/davec/.config/systemd/user/mcp-agentmemory.service`
- `/home/davec/.config/systemd/user/default.target.wants/mcp-agentmemory.service`
- `/home/davec/.config/systemd/user/multi-user.target.wants/mcp-agentmemory.service`

_Importance: 5 · Confidence: 1_
