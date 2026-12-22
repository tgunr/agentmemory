---
type: CommandRun
title: Git log shows local main commits ahead of upstream/main
description: Ran git log main --not upstream/main --oneline in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_ms68gl7v_bdf4da4ce75f
tags: ["git branch divergence", "commit history inspection", "hermes-agent", "commandrun"]
timestamp: 2026-07-29T15:22:03.496774+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 3
confidence: 1
---
# Summary

Executed git log to inspect commits on local main branch that are not in upstream/main. The output reveals 20 local commits spanning features, fixes, chores, and merges, indicating the local hermes-agent repository has diverged from upstream with various TUI, CLI, desktop, and gateway changes.

## Facts
- 20 local commits on main not present in upstream/main
- Latest local commit: 2f8b236cc Merge branch 'fix/gateway-profile-terminal-cwd'
- Notable commits include pnpm@10.13.1 lockfile regeneration and packageManager pin
- Features added: /route slash command, /project slash command, /model picker, /shell command, per-session cost in status bar
- Fixes include BlueBubbles self-answering echo loop, terminal config bridge profile scoping, Brave free provider API key resolution
- Exit code was 0 with no error

## Concepts
- git branch divergence
- commit history inspection
- hermes-agent

## Files
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
