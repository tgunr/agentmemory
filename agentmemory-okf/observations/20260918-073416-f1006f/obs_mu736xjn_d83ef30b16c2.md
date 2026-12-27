---
type: FileRead
title: Read SKILL.md maintenance guidelines (lines 101-122)
description: Skill library maintenance documentation at /Users/davec/.hermes/skills/rare/skill-library-maintenance/SKILL.md
resource: agentmemory://observation/obs_mu736xjn_d83ef30b16c2
tags: ["Skill library maintenance", "Duplicate command wiring", "Procedural memory", "Overlap reporting", "fileread"]
timestamp: 2026-09-18T15:01:45.681576+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 3
confidence: 1
---
# Summary

Read the tail end of the skill-library-maintenance SKILL.md document. The content covers troubleshooting duplicate command wiring, overlap reporting policy, post-action verification, and the philosophical rationale for keeping the skill library clean as procedural memory. This matters because it defines how the agent should maintain its own skill library and when (or when not) to initiate curation tasks.

## Facts
- File path: /Users/davec/.hermes/skills/rare/skill-library-maintenance/SKILL.md
- Read lines 101-122 of 122 total lines; file size 6955 bytes
- Duplicate skill wiring (both exec entry and quick_command) causes "No prompt" error; fix is to keep only exec entry, delete redundant skill, then run /reset
- This issue affected the /optimize port
- Overlap reporting rule: note overlaps in reply; background curator handles consolidation; do not silently merge
- Verification rule: confirm no pending real task remains after acting; if session was scaffolding, stay parked
- Library is the agent's procedural memory; unstructured library rots into obsolete one-shot fixes; fabricated entries actively harm

## Concepts
- Skill library maintenance
- Duplicate command wiring
- Procedural memory
- Overlap reporting

## Files
- `/Users/davec/.hermes/skills/rare/skill-library-maintenance/SKILL.md`

_Importance: 3 · Confidence: 1_
