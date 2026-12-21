---
type: Error
title: Memory replacement failed: exceeds 4096-char limit
description: Hermes quick-command dispatcher update
resource: agentmemory://observation/obs_mtkd93ca_61bd19316f1a
tags: ["memory character limit", "Hermes quick commands", "error"]
timestamp: 2026-09-02T17:24:40.614601+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 3
confidence: 1
---
# Summary

A memory replacement was attempted to update Hermes quick-command dispatcher documentation but was rejected because it exceeds the 4,096 character memory budget. The error lists current memory entries and instructs to either shorten the new content or remove stale entries before retrying in the same turn.

## Facts
- Memory write action 'replace' failed: new content would put memory at 4,100/4,096 chars
- Old text: "Hermes quick-command dispatcher only expands `$1` and `$@`; `$2/$3` pass through literally. Preferred session-transfer syntax: `/session-transfer <session_id_or_this> <target_profile> [project_name]`.
- New content adds /apply, /apply-show, and hermes config set quick_commands editing instructions
- System advised shortening new content or removing stale entries to make room before retrying

## Concepts
- memory character limit
- Hermes quick commands

## Files
- `memory`

_Importance: 3 · Confidence: 1_
