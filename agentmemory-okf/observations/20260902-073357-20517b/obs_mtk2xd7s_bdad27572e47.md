---
type: Search
title: Hermes cwd and launch directory behavior found
description: Session search for hermes-agent cwd launch returned prior setup guidance about global rules and working-directory behavior.
resource: agentmemory://observation/obs_mtk2xd7s_bdad27572e47
tags: ["Hermes agent configuration", "cwd resolution", "launch directory", "write guard", "AGENTS.md", "terminal config", "search"]
timestamp: 2026-09-02T12:35:37.380742+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

A session search surfaced earlier guidance on Hermes global rules and working-directory behavior. It explains that the default profile's terminal.cwd no longer overrides the launch directory, and that root config edits are guarded, requiring a terminal Python edit and verification.

## Facts
- Session search for "hermes-agent cwd launch" returned session 20260902_071201_524efa, titled "Set up global rules for agent", source tui, model kilo-auto/efficient.
- The prior guidance says the default profile's terminal.cwd no longer overrides the launch directory; launching hermes or hermes desktop from ~/.hermes/hermes-agent uses that launch directory instead of forcing home.
- The user had been in ~/.hermes/hermes-agent but Hermes appeared to use the home folder; they wanted rules for committing to a local branch, and the assistant had created a new local_changes branch instead.
- Direct edits to root ~/.hermes/config.yaml are blocked by a write guard; the assistant used a terminal Python script to remove a cwd: /Users/davec line under terminal: and planned to verify the change.
- Related context included reading /Users/davec/.hermes/hermes-agent/AGENTS.md, checking git branches and recent log, and loading skills hermes-agent and hermes-workspace-context.

## Concepts
- Hermes agent configuration
- cwd resolution
- launch directory
- write guard
- AGENTS.md
- terminal config

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/hermes-agent/AGENTS.md`

_Importance: 5 · Confidence: 1_
