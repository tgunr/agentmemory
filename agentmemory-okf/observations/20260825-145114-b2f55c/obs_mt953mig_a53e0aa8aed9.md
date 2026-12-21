---
type: FileRead
title: Read Hermes Ollama config.yaml lines 590-609
description: /Users/davec/.hermes/profiles/ollama/config.yaml
resource: agentmemory://observation/obs_mt953mig_a53e0aa8aed9
tags: ["Hermes configuration YAML", "exec command definitions", "security settings", "turboquant-mlx-work model switching", "fileread"]
timestamp: 2026-08-25T20:51:00.565235+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

Read a truncated section of the Hermes Ollama configuration YAML. The visible lines define several exec-type tools including a search tool and model-switching scripts, plus security configuration flags. The file is much larger than what was read, with more content available from line 610 onward.

## Facts
- File path: /Users/davec/.hermes/profiles/ollama/config.yaml
- Total file: 1016 lines, 25818 bytes
- Read range: lines 590-609 (truncated, continue at offset=610)
- Tool definitions seen: search (args_hint: search|status|remember|recall|grep), llamacpp-swap, tq14, tq27, reset — all type exec
- hooks_auto_accept: false
- security settings: allow_private_urls: false, redact_secrets: true, tirith_enabled: true
- tq14 runs tq_switch.sh 14; tq27 runs tq_switch.sh 27 from /Users/davec/MCP_Local/turboquant-mlx-work/

## Concepts
- Hermes configuration YAML
- exec command definitions
- security settings
- turboquant-mlx-work model switching

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 4 · Confidence: 1_
