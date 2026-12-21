---
type: Error
title: Memory add rejected: 4096-char limit exceeded, consolidation required
description: Ollama/TurboQuant lifecycle entry (591 chars) not persisted — memory at 3,692/4,096 chars
resource: agentmemory://observation/obs_mta8rt9q_147ad2fd49b7
tags: ["memory consolidation", "memory size limit", "LaunchAgent lifecycle", "Ollama serve", "TurboQuant switching", "tear_down_ollama", "SillyTavern concurrent use", "error"]
timestamp: 2026-08-26T15:21:34.148641+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

A memory write documenting that Ollama's launchd lifecycle is separate from TurboQuant's failed because the memory store is nearly full. The entry must be re-added after merging or pruning existing entries. The knowledge — that tq_switch.sh's stop path was patched with tear_down_ollama() while /tq14|/tq8|/tq27 switches deliberately leave Ollama running for SillyTavern — is currently unpersisted and would be lost unless consolidated and retried.

## Facts
- memory add returned success: false; store at 3,692/4,096 chars and the 591-char entry would exceed the limit.
- Tool instructed to consolidate now via 'replace' (merge overlapping entries into shorter ones) or 'remove' (drop stale/low-importance entries), then retry the add in the same turn.
- Unpersisted content: Ollama runs INDEPENDENTLY of the TurboQuant lifecycle; `ollama serve` on port :11434 is launched by ~/Library/LaunchAgents/net.polymicro.ollama.plist (KeepAlive, Disabled but was a manual orphan) and/or Ollama.app — NOT by com.turboquant.serve.
- Unpersisted content: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh (invoked by /tq-stop) was patched so its stop case also calls tear_down_ollama() (pkill 'ollama serve' + Ollama.app binaries).
- Unpersisted content: Ollama is intentionally NOT killed on /tq14|/tq8|/tq27 switches because it is used concurrently for SillyTavern roleplay.

## Concepts
- memory consolidation
- memory size limit
- LaunchAgent lifecycle
- Ollama serve
- TurboQuant switching
- tear_down_ollama
- SillyTavern concurrent use

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `~/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 5 · Confidence: 1_
