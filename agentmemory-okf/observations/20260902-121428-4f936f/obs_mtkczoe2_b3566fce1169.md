---
type: Search
title: Search for 'apply-last' pattern
description: Searching skill directory for usage of apply-last flag
resource: agentmemory://observation/obs_mtkczoe2_b3566fce1169
tags: ["command line arguments", "suggestion re-application", "optimize.py", "search"]
timestamp: 2026-09-02T17:17:21.335145+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 3
confidence: 1
---
# Summary

The search identified the implementation and usage documentation for the --apply-last flag. It is primarily used in the optimize.py script to re-apply suggestions from previous runs.

## Facts
- Found 7 matches for "apply-last" within /Users/davec/.hermes/skills
- optimize.py uses --apply-last to re-apply saved or cached suggestions
- The flag is implemented as a store_true action in optimize.py
- SKILL.md documentation references the use of the --apply-last flag for the /optimize command

## Concepts
- command line arguments
- suggestion re-application
- optimize.py

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 3 · Confidence: 1_
