---
type: FileRead
title: Session Consolidation Plan read
description: Plan to consolidate Abacus.ai, Grok, ChatGPT, Claude sessions into AgentMemory and basic-memory
resource: agentmemory://observation/obs_mthglgjq_d4e5d190969c
tags: ["session consolidation", "OKF v0.1 bundle", "AgentMemory ingestion", "basic-memory distillation", "cross-platform tagging", "fileread"]
timestamp: 2026-08-31T16:34:57.922170+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 6
confidence: 1
---
# Summary

Read the session consolidation plan, which outlines consolidating conversations from Abacus.ai, Grok, ChatGPT, and Claude onto this Mac using a unified OKF v0.1 bundle, a single reverse indexer into AgentMemory, and a basic-memory distillation stage. The plan reuses the existing Hermes export/ingest/distill pipeline as reference and specifies adapters, prefixes, frontmatter schema, idempotency, and secret handling.

## Facts
- Goal: consolidate sessions from Abacus.ai, Grok, ChatGPT, and Claude onto this Mac, index them in AgentMemory, and render readable notes in basic-memory.
- Hermes/local pipeline is the reference: export via hermes_conversation_export.py, ingest via okf_to_agentmemory.py, distill via am_distill.py (redacted name).
- Unified OKF v0.1 bundle: one markdown file per conversation with YAML frontmatter indicating source, session_id, timestamp, title, model, tags.
- Recommended file prefixes: hermes__, kilo__, abacus__, grok__, chatgpt__, claude__.
- Frontmatter must include at least type, title, resource, tags, timestamp, session_id, source.
- Adapters must skip secrets/credentials and be idempotent or append-only.
- Indexer into AgentMemory must be idempotent using mtime or source checksums and take secret from LAST AGENTMEMORY_SECRET line.
- Distillation stage only distills sessions with summary metadata and skips noisy telemetry titles.
- Pipeline directories: ~/data/consolidated-okf/imports/ for raw exports, ~/data/consolidated-okf/bundle/ for merged OKF home.
- Cross-platform tags include platform, source, model when known, and project/topic keywords when deducible.

## Concepts
- session consolidation
- OKF v0.1 bundle
- AgentMemory ingestion
- basic-memory distillation
- cross-platform tagging

## Files
- `/Users/davec/.hermes/plans/session-consolidation-plan.md`

_Importance: 6 · Confidence: 1_
