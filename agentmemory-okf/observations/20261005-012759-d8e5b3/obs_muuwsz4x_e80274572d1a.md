---
type: CommandRun
title: Duplicate SKILL.md scan across local and external roots
description: Identified 22 duplicate skill names, recommends keeping EXT copies
resource: agentmemory://observation/obs_muuwsz4x_e80274572d1a
tags: ["duplicate detection", "skill registry", "MD5 hash deduplication", "file synchronization", "commandrun"]
timestamp: 2026-10-05T07:09:25.087062+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

A Python deduplication script compared SKILL.md files between a local skills directory and an external knowledge volume, identifying 22 duplicated skill names. It MD5-hashed each file to detect content drift and recommended keeping the EXT (external) copy while dropping LOCAL duplicates, since quick_commands point to the external root. Two skills—hermes-workspace-context and model-selection-routing—show content drift between copies.

## Facts
- Python script scanned /Users/davec/.hermes/skills (LOC) and /Volumes/alpha/sources/hermes-knowledge/skills (EXT) for SKILL.md files
- Found 22 duplicate skill names across the two roots
- Most duplicates are content-identical ("same"); two show content drift: hermes-workspace-context and model-selection-routing
- Canonical copy prefers EXT path because quick_commands point there; LOCAL copies are marked DROP
- file-organizer, mcp-builder, and skill-creator each have 2 local copies to drop
- Exit code 0, no errors

## Concepts
- duplicate detection
- skill registry
- MD5 hash deduplication
- file synchronization

## Files
- `/Users/davec/.hermes/skills`
- `/Volumes/alpha/sources/hermes-knowledge/skills`

_Importance: 4 · Confidence: 1_
