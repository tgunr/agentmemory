---
type: CommandRun
title: List consolidated OKF data and related scripts
description: Inspected ~/data/consolidated-okf and ~/.hermes/scripts
resource: agentmemory://observation/obs_mti8c5ij_a07e66f48c7d
tags: ["OKF consolidation", "conversation export scripts", "commandrun"]
timestamp: 2026-09-01T05:31:32.967023+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 2
confidence: 1
---
# Summary

A directory listing confirmed the consolidated OKF bundle and its index/manifest files, plus the set of conversion and indexing scripts used to build and mirror it. This is routine environment inspection with no errors.

## Facts
- ~/data/consolidated-okf contains bundle/, import-manifest.json, indexed.json, and nightly.log
- bundle/ contains 1467 markdown files named like claude__<uuid>.md
- Relevant scripts include claude_to_okf.py, grok_to_okf.py, grok_tag.py, consolidate_conversations.py, okf_to_agentmemory.py, nightly_okf_index.sh, and hermes-okf-mirror.sh

## Concepts
- OKF consolidation
- conversation export scripts

## Files
- `~/data/consolidated-okf`
- `~/.hermes/scripts/claude_to_okf.py`
- `~/.hermes/scripts/consolidate_conversations.py`

_Importance: 2 · Confidence: 1_
