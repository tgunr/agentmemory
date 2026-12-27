---
type: CommandRun
title: Bundle counts and consolidation plan status for AI session migration
description: Terminal command listing bundle file prefixes, plan status, and available adapters
resource: agentmemory://observation/obs_mtj5ikga_4216c8ba5cb7
tags: ["AI conversation consolidation", "OKF format", "AgentMemory indexing", "abacus_to_okf adapter", "データエクスポート", "commandrun"]
timestamp: 2026-09-01T21:00:19.590066+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 6
confidence: 1
---
# Summary

A terminal command inspected the consolidation progress for migrating AI conversations from Abacus.ai, Grok, Claude, and ChatGPT into AgentMemory via OKF format. Abacus.ai, Grok, and Claude are fully done and indexed; only ChatGPT remains pending a data export. The output also confirmed the set of available adapter scripts and bundle file counts.

## Facts
- Bundle counts: 432 abacus, 293 claude, 121 grok, 784 hermes, 1 index, 268 kilo files in ~/data/consolidated-okf/bundle/
- Abacus.ai COMPLETE: 448 conversations exported via API (key s2_4fc6… works on all endpoints), 432 non-empty → OKF JSON + bundle docs → all 432 indexed into AgentMemory with 0 failures
- Raw Abacus JSON cached at /tmp/abacus-export/full/; adapter ~/.hermes/scripts/abacus_to_okf.py is idempotent and re-runnable
- Grok DONE (2026-08-31): 121 conversations → grok__*.md → indexed into AM (121 new, 0 failures)
- Claude DONE (2026-09-01): 282 conversations + 11 projects → claude__*.md → indexed into AM
- ChatGPT pending: needs data export from help.openai.com, not yet located on this Mac
- Available adapters: abacus_to_okf.py, claude_to_okf.py, grok_tag.py, grok_to_okf.py, hermes-okf-mirror.sh, nightly_okf_index.sh, okf_to_agentmemory.py

## Concepts
- AI conversation consolidation
- OKF format
- AgentMemory indexing
- abacus_to_okf adapter
- データエクスポート

## Files
- `~/data/consolidated-okf/bundle/`
- `~/.hermes/plans/session-consolidation-plan.md`
- `~/.hermes/scripts/abacus_to_okf.py`
- `~/.hermes/scripts/claude_to_okf.py`
- `~/.hermes/scripts/grok_to_okf.py`
- `/tmp/abacus-export/full/`

_Importance: 6 · Confidence: 1_
