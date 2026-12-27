---
type: file_edit
title: Patched kilo-agentmemory-integration skill documentation
description: skill_manage tool updated pipeline docs for Kilo-AgentMemory-Basic Memory sync
resource: agentmemory://observation/obs_my1d2eym_5db8a1c0f867
tags: ["skill documentation", "Kilo-AgentMemory integration", "CONTENT-HASH idempotency", "nightly cron job", "Basic Memory mirroring", "file_edit"]
timestamp: 2026-12-24T09:30:23.422063+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 5
confidence: 1
---
# Summary

The kilo-agentmemory-integration skill was patched to document an expanded three-step nightly pipeline that now includes Basic Memory mirroring alongside Kilo consolidation and AgentMemory indexing. The update relocates the bundle, increases the documented document count, and provides manual re-index commands for all three steps, ensuring idempotent synchronization across Hermes, Kilo, AgentMemory, and Basic Memory.

## Facts
- Bundle path changed from ~/data/consolidated-okf/bundle to ~/data/okf/bundle
- Document count increased from 750+ to 1500+ Hermes+Kilo docs
- Added am_to_basic_memory.py step mirroring AM session summaries to ~/.startup/basic-memory/summary/agentmemory/ (idempotent by am_session id)
- Wrapper ~/.hermes/scripts/nightly_okf_index.sh now runs three steps instead of two
- Nightly log path updated to ~/data/okf/nightly.log; script always exits 0, read last exit= line and indexer JSON block
- Cron job df2ba22a5941 runs nightly-okf-index at 03:17 daily
- Indexing remains idempotent via CONTENT-HASH, not mtime, to prevent AM duplicates

## Concepts
- skill documentation
- Kilo-AgentMemory integration
- CONTENT-HASH idempotency
- nightly cron job
- Basic Memory mirroring

## Files
- `~/.hermes/scripts/nightly_okf_index.sh`
- `~/.hermes/scripts/consolidate_conversations.py`
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/am_to_basic_memory.py`

_Importance: 5 · Confidence: 1_
