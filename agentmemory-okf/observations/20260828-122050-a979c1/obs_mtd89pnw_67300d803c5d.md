---
type: CommandRun
title: Diff shows projects.py differs across all Hermes profiles
description: Compared cc/ version against 8 profile variants
resource: agentmemory://observation/obs_mtd89pnw_67300d803c5d
tags: ["file diff", "profile synchronization", "Hermes profiles", "commandrun"]
timestamp: 2026-08-28T17:30:48.234071+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

A diff comparison of projects.py across all Hermes profiles revealed that every profile variant differs from the cc reference version, indicating profile-specific customizations or drift in the shared script.

## Facts
- Command ran in /Users/davec/.hermes/profiles
- Compared cc/skills/productivity/projects/scripts/projects.py against ai, default, develop, ollama, personal, ranch, shop, and systems profiles
- All 8 profiles reported DIFFERENT (files differ from cc reference)
- Exit code 0, no errors

## Concepts
- file diff
- profile synchronization
- Hermes profiles

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/ai/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/default/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/develop/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/ollama/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/personal/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/ranch/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/shop/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/systems/skills/productivity/projects/scripts/projects.py`

_Importance: 4 · Confidence: 1_
