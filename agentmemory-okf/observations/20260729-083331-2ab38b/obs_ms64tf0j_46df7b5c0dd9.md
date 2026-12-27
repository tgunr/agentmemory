---
type: CommandRun
title: Git status and log inspected in hermes-agent repository
description: Ran git status --short and git log --oneline -8 in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_ms64tf0j_46df7b5c0dd9
tags: ["git repository inspection", "pnpm lockfile", "hermes-agent", "TUI status bar", "slash commands", "profile management", "commandrun"]
timestamp: 2026-07-29T13:40:03.518718+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the git state of the hermes-agent repository. The working tree has two untracked pnpm-lock.yaml files, and the recent history shows active development on TUI cost display, slash commands for routing and project/model selection, BlueBubbles echo loop fixes, and profile-scoped terminal config bridging.

## Facts
- Two untracked pnpm-lock.yaml files exist: apps/desktop/pnpm-lock.yaml and pnpm-lock.yaml
- Most recent commit: 17afacfd4 chore: pin packageManager to pnpm@10.13.1
- Recent commits include feat(tui): show per-session cost in status bar and fix(gateway): break BlueBubbles self-answering echo loop on Tahoe
- Other recent commits: feat(cli): /route slash command, feat(desktop): /project slash command + /model picker reveal, fix(gateway): scope terminal config bridge to requested profile

## Concepts
- git repository inspection
- pnpm lockfile
- hermes-agent
- TUI status bar
- slash commands
- profile management

## Files
- `~/.hermes/hermes-agent`
- `apps/desktop/pnpm-lock.yaml`
- `pnpm-lock.yaml`

_Importance: 3 · Confidence: 1_
