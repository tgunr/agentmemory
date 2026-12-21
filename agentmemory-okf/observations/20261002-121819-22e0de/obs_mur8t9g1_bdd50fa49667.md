---
type: Search
title: Hermes worker profile config search returned no results
description: Searched max_turns, goals, agent, iteration across worker/default profiles
resource: agentmemory://observation/obs_mur8t9g1_bdd50fa49667
tags: ["Hermes worker profile configuration", "max_turns / agent iteration limits", "profilo worker Hermes", "search"]
timestamp: 2026-10-02T17:34:29.134224+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 2
confidence: 1
---
# Summary

An investigation into how the Hermes worker profile is configured (max_turns, goals, agent, iteration limits) found no matching configuration entries in worker/config.yaml, default/config.yaml, SOUL.md, or kanban files. This suggests these settings may not yet exist, are defined elsewhere, or use different key names than searched.

## Facts
- Grep on /Users/davec/.hermes/profiles/worker/config.yaml for max_turns|goals|^agent:|iteration returned exit code 1 (no matches)
- Grep on /Users/davec/.hermes/profiles/default/config.yaml for max_turns|^goals: produced no output
- Grep on /Users/davec/.hermes/profiles/worker/SOUL.md and /Users/davec/.hermes/kanban/*.md for max_turns|max-iterations produced no matches
- Overall terminal command exit code was 0

## Concepts
- Hermes worker profile configuration
- max_turns / agent iteration limits
- profilo worker Hermes

## Files
- `/Users/davec/.hermes/profiles/worker/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/worker/SOUL.md`
- `/Users/davec/.hermes/kanban/*.md`

_Importance: 2 · Confidence: 1_
