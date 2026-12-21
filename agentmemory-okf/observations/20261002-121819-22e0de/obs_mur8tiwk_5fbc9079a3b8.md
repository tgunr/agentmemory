---
type: CommandRun
title: Hermes CLI agent.max_turns config check
description: Compared default and worker profile settings
resource: agentmemory://observation/obs_mur8tiwk_5fbc9079a3b8
tags: ["Hermes CLI configuration", "agent.max_turns", "profile-based config", "commandrun"]
timestamp: 2026-10-02T17:34:41.393843+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 4
confidence: 1
---
# Summary

Ran hermes config get agent.max_turns on both default and worker profiles to compare turn limits. The default profile allows 60 turns while the worker profile has no limit set (null), indicating profile-specific agent configuration.

## Facts
- Hermes binary path: /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- Default profile agent.max_turns: 60
- Worker profile agent.max_turns: null (unset)
- Command exit code: 0

## Concepts
- Hermes CLI configuration
- agent.max_turns
- profile-based config

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 4 · Confidence: 1_
