---
type: CommandRun
title: SSH hermes skills check on remote host
description: Ran via SSH to 192.168.88.128 as davec
resource: agentmemory://observation/obs_mu75yb1y_7ac29f89b3b5
tags: ["hermes skills", "SSH remote command execution", "autonomous-ai-agents", "commandrun"]
timestamp: 2026-09-18T16:19:02.132672+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 5
confidence: 1
---
# Summary

Executed an SSH command on remote host 192.168.88.128 to locate the hermes binary and list skills matching CNC/Vectric/research/creative/autonomous keywords. Hermes is installed in the user's local bin directory. Several built-in and local skills exist, all categorized as autonomous-ai-agents, but no CNC-CAM, Vectric, research, or creative-specific skills were found.

## Facts
- Connected via SSH to 192.168.88.128 (ED25519 host key added)
- Hermes binary found at /Users/davec/.local/bin/hermes (159 bytes, executable)
- No hermes binary at /usr/local/bin/hermes or /opt/homebrew/bin/hermes
- hermes skills list returned 8 skills, all under category autonomous-ai-agents
- Skills listed: claude-code, codex, computer-use, hermes-agent, hermes-connectivity, hermes-mcp-management, merge-reconciler, opencode
- Skill types: builtin for first four and opencode; local for hermes-connectivity, hermes-mcp-management, merge-reconciler
- All skills are enabled
- Grep filter (cnc-cam|vectric|research|creative|autonomous) matched only the category name autonomous-ai-agents
- Command exit code: 0

## Concepts
- hermes skills
- SSH remote command execution
- autonomous-ai-agents

## Files
- `/tmp/pro-hermes.txt`
- `/Users/davec/.local/bin/hermes`

_Importance: 5 · Confidence: 1_
