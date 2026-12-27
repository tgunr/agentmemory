---
type: CommandRun
title: Skill directory deduplication moved 26 duplicate dirs to quarantine
description: Python script via execute_code scanned LOCAL and EXT skill roots
resource: agentmemory://observation/obs_muuwz5tn_b6c3b847b5ab
tags: ["file deduplication", "quarantine directory", "skill directory management", "commandrun"]
timestamp: 2026-10-05T07:14:13.688547+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

A Python script deduplicated SKILL.md-bearing directories across a local and external skills root by matching on the 'name:' field. For each duplicate name it kept the external copy (or first found) and moved the other directory tree into a timestamped quarantine folder, relocating 26 directories total.

## Facts
- LOCAL root: /Users/davec/.hermes/skills
- EXT root: /Volumes/alpha/sources/hermes-knowledge/skills
- Quarantine dir: /Users/davec/.hermes/cache/scratch/dedup-quarantine-20261005-021413
- 26 duplicate directories moved to quarantine
- Preference: keep EXT copy when available, otherwise first found
- 23 skills kept, sourced from kilocode, autonomous-ai-agents, durable-objects, sandbox-migrate-to-next, rare

## Concepts
- file deduplication
- quarantine directory
- skill directory management

## Files
- `/Users/davec/.hermes/skills`
- `/Volumes/alpha/sources/hermes-knowledge/skills`
- `/Users/davec/.hermes/cache/scratch/dedup-quarantine-20261005-021413`

_Importance: 5 · Confidence: 1_
