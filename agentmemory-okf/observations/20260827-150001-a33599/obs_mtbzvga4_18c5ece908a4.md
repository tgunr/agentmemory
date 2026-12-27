---
type: Error
title: Memory add failed: capacity exceeded
description: Hermes memory store at 4,029/4,096 chars; cannot add 332-char entry
resource: agentmemory://observation/obs_mtbzvga4_18c5ece908a4
tags: ["memory consolidation", "Hermes quick-command dispatcher", "/session-transfer slash command", "error"]
timestamp: 2026-08-27T20:47:59.780922+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

A memory write operation failed because the Hermes memory store is nearly full (4,029 of 4,096 chars). The entry that could not be added records confirmed behavior of the Hermes quick-command dispatcher ($1/$@ expansion only) and the /session-transfer slash command syntax. The user must consolidate existing entries before this information can be persisted.

## Facts
- Memory action "add" returned success=false; error states memory is at 4,029/4,096 chars
- The blocked entry (332 chars) documents Hermes quick-command dispatcher: only $1 and $@ are expanded; $2/$3/... pass through literally
- Preferred slash syntax documented: /session-transfer <session_id_or_this> <target_profile> [project_name]
- System instructs to consolidate using 'replace' to merge overlapping entries or 'remove' stale entries before retrying
- Current entries include Hermes 2-Mac setup, CAD non-destructive file rule, Kilo/VS Code slash commands, secrets handling, local model config (Ollama qwen3:14b), agent update workflow on tg-main branch, mini-suspend memory guidance, and BlueBubbles removal

## Concepts
- memory consolidation
- Hermes quick-command dispatcher
- /session-transfer slash command

## Files
- `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13`
- `~/.config/kilo/command/`
- `~/.hermes/hermes-agent`
- `~/.hermes/scripts/ollama-switch.sh`

_Importance: 5 · Confidence: 1_
