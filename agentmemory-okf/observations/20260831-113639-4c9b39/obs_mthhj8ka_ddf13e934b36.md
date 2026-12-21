---
type: FileRead
title: Session consolidation plan for external chat histories
description: Read plan describing unified OKF ingestion into AgentMemory and basic-memory notes.
resource: agentmemory://observation/obs_mthhj8ka_ddf13e934b36
tags: ["session consolidation", "OKF v0.1", "AgentMemory ingestion", "basic-memory distillation", "conversation export adapters", "YAML frontmatter provenance", "idempotent ingestion", "source checksums", "fileread"]
timestamp: 2026-08-31T17:01:13.877961+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 6
confidence: 1
---
# Summary

Read the session consolidation plan that defines how to import conversations from Abacus.ai, Grok, ChatGPT, and Claude into a unified OKF v0.1 bundle, ingest into AgentMemory, and distill to basic-memory. The plan specifies directories, adapter prefixes, frontmatter requirements, idempotency, and verification commands. External export formats and locations remain uninspected, so the next work is platform-specific adapter reconnaissance and implementation.

## Facts
- Plan goal: consolidate sessions from Abacus.ai, Grok, ChatGPT, and Claude onto this Mac, index them in AgentMemory, and render readable notes in basic-memory.
- Hermes/local is the reference pipeline: export via hermes_conversation_export.py, ingest via okf_to_agentmemory.py, and distill via a redacted AgentMemory script.
- Design uses a unified OKF v0.1 bundle; each imported conversation becomes one markdown file with standardized YAML frontmatter including provenance fields source, session_id, timestamp, title, model, and tags.
- A single reverse indexer into AgentMemory reuses the existing OKF-to-AgentMemory pattern; importers should be idempotent using mtime or source checksums, and the secret should be taken from the LAST AGENTMEMORY_SECRET line.
- basic-memory distillation runs after AgentMemory ingestion and renders AgentMemory session summaries as human-readable markdown notes; only sessions with summary metadata should be distilled, and noisy telemetry titles should be skipped.
- Cross-platform tagging should include platform, source, model when known, and project/topic keywords when deducible.
- Implementation directories are ~/data/consolidated-okf/imports/ for raw external exports and ~/data/consolidated-okf/bundle/ as the merged OKF home; original exports must remain untouched.
- Recommended adapter prefixes are hermes__, kilo__, abacus__, grok__, chatgpt__, and claude__.
- Each adapter must emit YAML frontmatter with at least type, title, resource, tags, timestamp, session_id, and source; include user/assistant message blocks; skip secrets/credentials; and be idempotent or append-only.
- The merge step updates consolidate_conversations.py to include new adapters, maintains index.md, and groups by source newest-first.
- AgentMemory ingestion runs okf_to_agentmemory.py against the merged bundle and verifies with /agentmemory/search and /agentmemory/health; if AgentMemory is corrupted during restart, the plan references a known safe restart block.
- The distillation step runs the redacted AgentMemory script after ingestion and inspects vault notes for completeness; the read output was truncated near Step 5 after "Avoid editing va".
- External platform export formats and local locations are mostly unknown; likely sources include UI/account exports, ~/Downloads, project folders, /Volumes/AI/Abacus, and local app data.

## Concepts
- session consolidation
- OKF v0.1
- AgentMemory ingestion
- basic-memory distillation
- conversation export adapters
- YAML frontmatter provenance
- idempotent ingestion
- source checksums
- mtime-based dedupe

## Files
- `/Users/davec/.hermes/plans/session-consolidation-plan.md`

_Importance: 6 · Confidence: 1_
