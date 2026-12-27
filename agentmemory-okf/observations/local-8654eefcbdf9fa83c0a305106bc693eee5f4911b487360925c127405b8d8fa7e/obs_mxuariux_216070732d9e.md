---
type: CommandRun
title: Tailscale up executed on PVE host
description: Tailscale up with sudo on PVE host
resource: agentmemory://observation/obs_mxuariux_216070732d9e
tags: ["tailscale", "sudo privilege escalation", "terminal command execution", "commandrun"]
timestamp: 2026-12-19T10:51:32.793801+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A tailscale up command was run with sudo on a PVE host to configure Tailscale networking. The process waited 20 seconds for interactive authentication via the provided login URL but was canceled before completion, exiting with code 0. The sudo invocation was flagged for privilege use and auto-approved.

## Facts
- Command duration: 22953ms
- Exit code: 0, status: ok
- Tailscale hostname set to pve, accept-dns disabled
- Authentication URL: https://login.tailscale.com/a/g2cd4f2d64bbc787d
- Command timed out with "context canceled" while awaiting authentication
- Sudo command auto-approved by smart approval due to privilege flags

## Concepts
- tailscale
- sudo privilege escalation
- terminal command execution

## Files
- `/home/davec`

_Importance: 5 · Confidence: 1_
