---
type: CommandRun
title: Inspected Hermes curator config and least-used curator list
description: Ran `hermes config get curator --json` and `hermes curator usage` from ~; exit code 0
resource: agentmemory://observation/obs_murajt8k_dde247345051
tags: ["Hermes agent curator", "memory consolidation", "configuration inspection", "commandrun"]
timestamp: 2026-10-02T18:23:07.458313+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

The command inspected the Hermes curator scheduling/retention configuration and the least-used curator inventory. It reveals consolidation is disabled and that only one curator has ever run, which is relevant context for deciding whether to adjust curator cadence or enable consolidation.

## Facts
- Curator config: enabled true, interval_hours 168, min_idle_hours 2, stale_after_days 14, archive_after_days 30, consolidate false, prune_builtins true, archive_ttl_days 0, backup enabled with keep 5.
- `hermes curator usage` shows only project-name-master with any usage (hub, 1 invocation, never-used columns 0, 37d ago); all listed curators are 0/never.
- Most curators have zero invocations and are never used, including bundled and agent-type ones like browser-authentication, duckduckgo-search, polymarket, spotify.

## Concepts
- Hermes agent curator
- memory consolidation
- configuration inspection

_Importance: 2 · Confidence: 1_
