---
type: CommandRun
title: Inspect duplicate/nested SKILL.md files in ~/.hermes/skills
description: Compared agentmemory and affinity-workflows skill copies to identify canonical versions
resource: agentmemory://observation/obs_mu73exxv_a4bc0b2cef16
tags: ["skill deduplication", "SKILL.md canonical version", "hermes skills directory", "commandrun"]
timestamp: 2026-09-18T15:07:59.440102+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Inspected both duplicated skill trees to determine which copy is authoritative. The top-level agentmemory skill is newer but much smaller than the nested one, while the outer affinity-workflows skill is newer and larger than its nested copy. These mismatches indicate conflicting duplicate skill definitions that may need reconciliation.

## Facts
- ~/.hermes/skills/agentmemory-hermes-integration/SKILL.md: mtime Sep 8 11:31:29 2026, size 3187
- ~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md: mtime Aug 23 04:31:50 2026, size 72656; directory has 3 entries
- ~/.hermes/skills/creative/affinity-workflows/SKILL.md: mtime Jul 7 08:28:53 2026, size 3397
- ~/.hermes/skills/creative/affinity-workflows/affinity-workflows/SKILL.md: mtime Jul 6 18:02:28 2026, size 2909; contains only SKILL.md

## Concepts
- skill deduplication
- SKILL.md canonical version
- hermes skills directory

## Files
- `~/.hermes/skills/agentmemory-hermes-integration/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`
- `~/.hermes/skills/creative/affinity-workflows/SKILL.md`
- `~/.hermes/skills/creative/affinity-workflows/affinity-workflows/SKILL.md`

_Importance: 5 · Confidence: 1_
