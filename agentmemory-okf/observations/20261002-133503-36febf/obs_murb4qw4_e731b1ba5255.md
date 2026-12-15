---
type: CommandRun
title: Check Hermes Curator Status
description: Reviewing managed vs unmanaged skills and activity metrics
resource: agentmemory://observation/obs_murb4qw4_e731b1ba5255
tags: ["skill management", "provenance marker", "hermes curator", "stale skills", "commandrun"]
timestamp: 2026-10-02T18:39:24.191600+00:00
source: agentmemory
session_id: 20261002_133503_36febf
importance: 3
confidence: 1
---
# Summary

The user executed a status check on the Hermes Curator to understand the current state of skill management. This reveals a large number of unmanaged skills and provides insights into skill usage patterns and staleness.

## Facts
- Curator manages 67 skills (55 agent-created, 12 bundled); 49 are active, 18 are stale.
- 68 skills are currently unmanaged (no provenance marker).
- Consolidation (LLM merge pass) is currently turned off.
- Most active skill: email-inbox-triage (activity=1029).
- Least recently active top skill: hermes-plugin-management (12d ago).

## Concepts
- skill management
- provenance marker
- hermes curator
- stale skills

## Files
- `/Users/davec/.hermes/logs/curator/20261002-181022`

_Importance: 3 · Confidence: 1_
