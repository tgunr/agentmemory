---
type: CommandRun
title: Listed 18 local commits ahead of upstream/main
description: Ran git cherry in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxiwpqb2_f51e88b4e140
tags: ["git cherry", "unpushed commits", "commit history", "commandrun"]
timestamp: 2026-12-11T11:32:46.574626+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

Ran git cherry to compare local main against upstream/main in the Hermes agent repository. The output shows 18 unpushed local commits spanning fixes and features across quick commands, gateway, kanban, desktop, projects, TUI, models, config, and i18n. This establishes the current divergence between the local branch and its upstream.

## Facts
- Executed `git cherry -v upstream/main main | head -30` in ~/.hermes/hermes-agent
- 18 commits exist locally but not in upstream/main (all prefixed with +)
- Command completed with exit code 0 in 2152ms
- Notable commits include Apple Foundation Model support, projects hierarchy (parent_id), and /projects switching across TUI, CLI, and Desktop

## Concepts
- git cherry
- unpushed commits
- commit history

## Files
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
