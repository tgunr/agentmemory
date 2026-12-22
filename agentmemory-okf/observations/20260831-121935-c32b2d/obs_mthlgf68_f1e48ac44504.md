---
type: CommandRun
title: Grok doc tagging dry-run maps 121 docs across 14 buckets
description: Executed ~/.hermes/scripts/grok_tag.py --dry-run to preview bucket-to-project classification
resource: agentmemory://observation/obs_mthlgf68_f1e48ac44504
tags: ["grok docs tagging", "bucket-to-project mapping", "dry-run analysis", "commandrun"]
timestamp: 2026-08-31T18:51:00.941233+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

Ran the grok_tag.py script in dry-run mode to analyze how 121 grok documents are distributed across thematic buckets and preview their mapping to projects. The output lists bucket counts with suggested merges for cooking, leveler, and carltoncrafted into same-named projects, and shows specific ai-dev document titles. This was a read-only analysis preview with no changes applied.

## Facts
- Script ~/.hermes/scripts/grok_tag.py ran with --dry-run flag, exit code 0
- 121 grok docs found in bundle across 14 buckets
- Largest buckets: misc (31), ai-dev (17), chatter (13), cooking (12), ranch (10)
- Suggested merges: cooking -> recipies, leveler -> leveler, carltoncrafted -> carltoncrafted
- ai-dev bucket contains 17 docs including SuperGrok Web App Builder, macMLX Native macOS LLM Toolchain, SQL Query Assistant Skill, Xcode Launch Failure macOS Beta Fix, API Tool Type Schema Fix, Password Warning for Skills
- Smallest buckets: aviation (1), shop/pets/finance (2 each)

## Concepts
- grok docs tagging
- bucket-to-project mapping
- dry-run analysis

## Files
- `~/.hermes/scripts/grok_tag.py`

_Importance: 5 · Confidence: 1_
