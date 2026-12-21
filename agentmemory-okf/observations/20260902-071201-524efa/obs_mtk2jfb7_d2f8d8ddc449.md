---
type: CommandRun
title: AGENTS.md location and git history check
description: Terminal command inspected AGENTS.md files and git history in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mtk2jfb7_d2f8d8ddc449
tags: ["git history", "AGENTS.md", "documentation version control", "commandrun"]
timestamp: 2026-09-02T12:24:46.909618+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 3
confidence: 1
---
# Summary

The terminal command verified AGENTS.md file locations and git history. It confirmed that ~/.hermes/hermes-agent tracks AGENTS.md changes across three documentation commits, while a standalone AGENTS.md exists in the user's home directory but not under ~/.hermes/. The home directory itself is not under version control.

## Facts
- ~/.hermes/hermes-agent is a git repository with 3 commits touching AGENTS.md
- Latest commit: 14c59f0b50 docs(agents-md): Bot Mode canonical-chat invariant is name-identity — corrections folded in
- ~/AGENTS.md exists (5359 bytes, owned by davec, dated Aug 10 10:44)
- ~/.hermes/AGENTS.md does not exist
- Home directory ~ is not a git repository
- Working directory was /Users/davec/.hermes/hermes-agent

## Concepts
- git history
- AGENTS.md
- documentation version control

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/AGENTS.md`

_Importance: 3 · Confidence: 1_
