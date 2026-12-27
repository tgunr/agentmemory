---
type: Error
title: Memory add failed: capacity limit exceeded
description: post_tool_call hook, memory tool action=add
resource: agentmemory://observation/obs_mtdafe8f_6f0b3dcee7d8
tags: ["memory capacity management", "Hermes quick-command $@ argument forwarding", "bash $1 vs $@ argument collapsing", "error"]
timestamp: 2026-08-28T18:31:12.587558+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

A memory write was rejected because the store is near capacity. The entry being added contained important guidance about Hermes quick-command argument forwarding ($@ vs $1) and CWD extraction via __HERMES_CWD__ markers, but it must wait until existing entries are consolidated.

## Facts
- Memory usage was 1,956/2,200 chars; adding the new 772-char entry would exceed the 2,200-char limit.
- Error instructs to consolidate via 'replace' (merge overlapping entries) or 'remove' (stale/less important entries), then retry in the same turn.
- The rejected entry documented Hermes quick-command rules: forward optional flags via bare $@, never hardcode flags or use $1/"$1", because dispatch expands $@ to one shlex-quoted argv token per word.
- 8 current entries exist, covering AgentMemory integration, CNC profile, Affinity 2, DTF decals, UV printing, macOS host issues, /Volumes/davec warning, and workspace org preference.

## Concepts
- memory capacity management
- Hermes quick-command $@ argument forwarding
- bash $1 vs $@ argument collapsing

## Files
- `tools/environments/base.py`

_Importance: 5 · Confidence: 1_
