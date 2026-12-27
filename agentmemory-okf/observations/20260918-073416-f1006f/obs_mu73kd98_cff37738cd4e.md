---
type: CommandRun
title: Inspect agentmemory-hermes-integration skill references
description: Grep for consolidation/OKF/title/memory-compact terms and list skill reference files
resource: agentmemory://observation/obs_mu73kd98_cff37738cd4e
tags: ["Agent Memory Hermes integration", "skill reference files", "memory compaction", "OKF export", "title sync", "engine registry corruption", "session database fix", "commandrun"]
timestamp: 2026-09-18T15:12:12.568601+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 2
confidence: 1
---
# Summary

An inspection command was run to locate consolidation, OKF creation, title sync, and memory compaction guidance within the agentmemory-hermes-integration skill. The SKILL.md contained none of those terms, while the references folder holds 12 related documents covering export, mirror, corruption, and sync issues. This indicates detailed operational guidance is split across reference files rather than the main skill page.

## Facts
- Grep for consolidate, okf create, title-new, and memory compact in ~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md returned no matching lines.
- The references/ directory under ~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/ contains 12 markdown files: agentmemory-debian-server.md, compression-tuning.md, engine-registry-corruption.md, hermes-conversation-export.md, memory-status-artifact.md, observer-audit-notes.md, okf-export-invocation-stopped.md, okf-export.md, okf-mirror.md, session-db-fix.md, title-sync-stuck-active.md, and viewer-firstrun.md.
- The top-level ~/.hermes/skills/agentmemory-hermes-integration/ directory contains only SKILL.md (3187 bytes, dated Sep 8 11:31).

## Concepts
- Agent Memory Hermes integration
- skill reference files
- memory compaction
- OKF export
- title sync
- engine registry corruption
- session database fix

## Files
- `~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/references/`
- `~/.hermes/skills/agentmemory-hermes-integration/`

_Importance: 2 · Confidence: 1_
