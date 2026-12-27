---
type: CommandRun
title: Skill dedup plan generated: 23 duplicate names, 26 dirs marked for removal
description: Post-tool analysis of duplicate HERMES skill directories across LOCAL and EXT skill roots
resource: agentmemory://observation/obs_muuwy4j3_11fe43647c6f
tags: ["skill deduplication", "manifest generation", "file deduplication", "commandrun"]
timestamp: 2026-10-05T07:13:25.356630+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

Python code scanned two skills directories for SKILL.md files, grouped them by skill name, and produced a deduplication manifest. EXT-rooted skills take precedence as the canonical copy; LOCAL duplicates are marked DROP. No files were deleted yet—the plan is staged at /tmp/dedup_plan.txt for review before removal.

## Facts
- Scanned /Users/davec/.hermes/skills (LOCAL) and /Volumes/alpha/sources/hermes-knowledge/skills (EXT) for SKILL.md files
- Found 23 duplicated skill names across the two roots
- Identified 26 directories to remove as duplicates
- Canonical resolution rule: EXT path wins when present, otherwise LOCAL path is kept
- Dedup manifest written to /tmp/dedup_plan.txt listing KEEP and DROP paths per skill
- Some skills have multiple drops (file-organizer: 2 drops, mcp-builder: 2 drops, skill-creator: 2 drops)
- First 40 lines of the plan were printed; output was truncated after wrangler entry

## Concepts
- skill deduplication
- manifest generation
- file deduplication

## Files
- `/tmp/dedup_plan.txt`
- `/Users/davec/.hermes/skills`
- `/Volumes/alpha/sources/hermes-knowledge/skills`

_Importance: 5 · Confidence: 1_
