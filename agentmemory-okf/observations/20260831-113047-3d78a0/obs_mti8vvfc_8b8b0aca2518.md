---
type: FileRead
title: Session consolidation plan (lines 85-113): distillation, sequencing, verification, risks, next actions
description: Plan at /Users/davec/.hermes/plans/session-consolidation-plan.md
resource: agentmemory://observation/obs_mti8vvfc_8b8b0aca2518
tags: ["session consolidation", "basic-memory distillation", "agent memory import", "idempotency", "fileread"]
timestamp: 2026-09-01T05:46:53.011570+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 7
confidence: 1
---
# Summary

The tail of the session-consolidation plan defines the distillation step, sequencing strategy, verification criteria, risks, and next actions. It establishes a local-first then easiest-to-hardest adapter rollout, with explicit idempotency and secret-scrubbing requirements.

## Facts
- Step 5: distill to basic-memory after AM ingestion; inspect vault notes; avoid editing vault files while basic-memory MCP watcher runs.
- Sequencing: Hermes/Kilo local pipeline first, then smallest external adapter; external platforms ordered easiest to hardest: ChatGPT export → Claude export → Grok → Abacus.ai.
- Verification: OKF markdown files start with --- and contain type: Conversation; AM /agentmemory/search returns imported sessions; basic-memory vault notes link back to source/session IDs; re-run imports without duplicates (idempotency).
- Risks: unknown source schema; secrets in exports (scrub tokens/keys/URLs); large exports (batch, progress to temp JSONL/CSV before markdown conversion); AM restart corruption (use safe restart pattern, wait for /health 401 before indexer); basic-memory watcher pollution (stop watcher before bulk edits).
- Next actions: locate exports for Abacus.ai/Grok/ChatGPT/Claude; inspect one sample each; confirm AgentMemory health; implement one importer end-to-end.

## Concepts
- session consolidation
- basic-memory distillation
- agent memory import
- idempotency

## Files
- `/Users/davec/.hermes/plans/session-consolidation-plan.md`

_Importance: 7 · Confidence: 1_
