---
type: CommandRun
title: Inspected Hermes config max_turns across profiles
description: Ran terminal command to list profiles/default and check max_turns in root and profile configs
resource: agentmemory://observation/obs_mur8tg2m_418a60fd0f4d
tags: ["Hermes config", "max_turns", "profile configuration inheritance", "commandrun"]
timestamp: 2026-10-02T17:34:37.722630+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 5
confidence: 1
---
# Summary

The agent inspected the Hermes configuration directory to determine effective max_turns settings. It found that neither the default nor worker profile overrides max_turns, so both inherit from the root config, which defines two max_turns values (60 at line 14 and 20 at line 329), potentially indicating different contexts or a duplicate/legacy key.

## Facts
- Working directory: /Users/davec/.hermes
- profiles/default/ contents: SOUL.md, audio_cache, backups, cache, config.yaml, config.yaml.bak files, cron
- No max_turns override in profiles/default/config.yaml or profiles/worker/config.yaml; both inherit root
- Root config.yaml has max_turns: 60 at line 14 and max_turns: 20 at line 329

## Concepts
- Hermes config
- max_turns
- profile configuration inheritance

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
