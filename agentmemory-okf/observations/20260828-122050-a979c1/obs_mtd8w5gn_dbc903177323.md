---
type: CommandRun
title: Refusing background curator write_file for skill 'projects'
description: skill_manage tool blocked write to references/use-command.md
resource: agentmemory://observation/obs_mtd8w5gn_dbc903177323
tags: ["curator-managed skills", "skill adoption", "background curation restrictions", "hermes curator adopt", "commandrun"]
timestamp: 2026-08-28T17:48:15.138250+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

The curator attempted to autonomously write documentation for the `use` command into references/use-command.md as part of skill 'projects' management, but the skill_manage tool rejected the write because the skill is not curator-managed (created_by=None). User-owned skills require explicit adoption via `hermes curator adopt projects` before autonomous curation can modify them. This establishes a boundary: background curation cannot touch user-owned skills without opt-in.

## Facts
- Action attempted: write_file for skill 'projects' to references/use-command.md
- Error: Refusing background curator write_file — skill is not curator-managed (created_by=None)
- User-owned skills are off-limits to autonomous curation
- Required action: run `hermes curator adopt projects` to opt the skill in
- The documentation being written covers the `use` command design and maintenance notes

## Concepts
- curator-managed skills
- skill adoption
- background curation restrictions
- hermes curator adopt

## Files
- `references/use-command.md`

_Importance: 5 · Confidence: 1_
