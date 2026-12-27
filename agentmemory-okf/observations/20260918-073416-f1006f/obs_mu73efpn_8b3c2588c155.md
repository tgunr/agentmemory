---
type: CommandRun
title: Duplicate SKILL.md name fields found
description: Recursive grep across ~/.hermes/skills
resource: agentmemory://observation/obs_mu73efpn_8b3c2588c155
tags: ["skill names", "duplicate detection", "Hermes skills", "commandrun"]
timestamp: 2026-09-18T15:07:35.816599+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

The command scanned all SKILL.md files under ~/.hermes/skills and identified two skill names appearing more than once. This indicates duplicate skill definitions that may need disambiguation or cleanup.

## Facts
- Command: grep -rh "^name:" ~/.hermes/skills --include="SKILL.md" | sort | uniq -d
- Exit code: 0
- Duplicate skill names: affinity-workflows, agentmemory-hermes-integration

## Concepts
- skill names
- duplicate detection
- Hermes skills

## Files
- `~/.hermes/skills`

_Importance: 5 · Confidence: 1_
