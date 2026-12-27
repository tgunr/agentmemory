---
type: Observation
title: Memory updated: Ollama replaces TurboQuant-MLX, Hermes dispatcher refined
description: post_tool_call hook, memory write operation
resource: agentmemory://observation/obs_mtbzvs3f_f2013eed8e77
tags: ["local model server", "Ollama", "TurboQuant-MLX", "quick_command dispatcher", "session-transfer", "memory write", "observation"]
timestamp: 2026-08-27T20:48:15.085163+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

Applied 3 memory operations: condensed local model docs to state Ollama replaces TurboQuant-MLX as the single local server; replaced detailed Hermes-agent branch/workflow documentation with quick-command dispatcher syntax ($1/$@ expansion, session-transfer format); removed a 2026-08-22 feedback note. Memory now at 74% capacity with 9 entries.

## Facts
- Ollama is the single local model server, default qwen3:14b at :11434, kept up by net.polymicro.ollama.plist
- TurboQuant-MLX retired; /tqNN quick_commands repurposed to ~/.hermes/scripts/ollama-switch.sh
- Hermes quick-command dispatcher only expands $1 and $@; $2/$3 pass through literally
- Preferred session-transfer syntax: /session-transfer <session_id_or_this> <target_profile> [project_name]
- Hermes-agent branch/workflow details (tg-main, commit 5dd05917, tgpush alias) replaced by concise dispatcher docs
- Removed obsolete feedback note dated 2026-08-22 about debugging live systems
- Memory usage: 74% — 3,051/4,096 chars, 9 entries after 3 applied operations

## Concepts
- local model server
- Ollama
- TurboQuant-MLX
- quick_command dispatcher
- session-transfer
- memory write

_Importance: 4 · Confidence: 1_
