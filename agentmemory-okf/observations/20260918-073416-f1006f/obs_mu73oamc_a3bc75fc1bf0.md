---
type: Search
title: Duplicate skill name "affinity-workflows" found
description: Scan of ~/.hermes/skills SKILL.md name fields
resource: agentmemory://observation/obs_mu73oamc_a3bc75fc1bf0
tags: ["skill manifest", "duplicate detection", "affinity-workflows", "search"]
timestamp: 2026-09-18T15:15:15.776058+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

A scan of skill manifests found that "affinity-workflows" is the only duplicated skill name, appearing twice. This likely indicates either a redundant skill directory or a copy that needs deduplication/renaming to avoid conflicts.

## Facts
- Two SKILL.md files under ~/.hermes/skills declare name: affinity-workflows
- All other skill names (yuanbao, xcode-*, weekly-review-planning, etc.) are unique
- Command checked for duplicate name: lines across all SKILL.md files

## Concepts
- skill manifest
- duplicate detection
- affinity-workflows

## Files
- `~/.hermes/skills`

_Importance: 4 · Confidence: 1_
