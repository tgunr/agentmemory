---
type: CommandRun
title: Listed Hermes skills directory contents
description: Terminal command checked for gws/himalaya binaries and listed ~/.hermes/skills
resource: agentmemory://observation/obs_mxv0u554_cb9feef08efd
tags: ["command execution", "Hermes skills", "skills directory", "~/.hermes/skills", "commandrun"]
timestamp: 2026-12-19T23:01:25.000960+00:00
source: agentmemory
session_id: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to check for gws/himalaya binaries (none found) and list the contents of ~/.hermes/skills, revealing 48 skill directories. This appears to be an environment reconnaissance step to understand available Hermes skills and tooling.

## Facts
- Tool: terminal, exit_code: 0, status: ok, duration: 1696ms
- Command: which gws himalaya 2>/dev/null; ls ~/.hermes/skills 2>/dev/null | head -50; date
- ~/.hermes/skills contains 48 skill directories including agent-memory-infrastructure, apple, devops, github, hermes-gateway-service, hermes-multi-machine-sync, mcp, note-taking, productivity, research, session-consolidation, slicer-automation
- Date output: Sat Dec 19 05:01:24 PM CST 2026
- Task ID: cron:579965e2d62f:51da55c9d1694490876af2e6a2e84bbb

## Concepts
- command execution
- Hermes skills
- skills directory
- ~/.hermes/skills

## Files
- `~/.hermes/skills`

_Importance: 4 · Confidence: 1_
