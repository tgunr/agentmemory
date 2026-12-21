---
type: FileRead
title: Read conversation_compression_manual.py source
description: First 130 lines of manual compression logic shared across CLI, gateway, TUI and ACP
resource: agentmemory://observation/obs_munxjwip_969aece70c19
tags: ["manual compression", "/compress command", "CompressRequest", "CompressResult", "prompt-cache invariant", "fileread"]
timestamp: 2026-09-30T09:55:58.173247+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

Read the first 130 lines of the shared manual compression module that powers /compress across all Hermes surfaces. It centralizes argument parsing, token estimation, and the compress_now core so flag handling and lock-skip wording cannot drift between CLI, gateway, TUI, and ACP. The truncated output shows dataclass definitions and the start of the compression entry point.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/agent/conversation_compression_manual.py
- Read via hermes_tools.read_file with limit=130; output truncated around line 73
- Defines CompressRequest dataclass with fields: preview, aggressive, partial, keep_last=2, focus_topic
- Defines CompressResult dataclass with statuses: "preview" | "compressed" | "lock_skipped" | "nothing_to_do"
- Constants: AGGRESSIVE_UNSUPPORTED refusal message, MIN_MESSAGES = 4
- Functions exposed: parse_compress_args, estimate_request_tokens, compress_now
- Module docstring states manual compression is the ONE sanctioned history mutation preserving prompt-cache invariance

## Concepts
- manual compression
- /compress command
- CompressRequest
- CompressResult
- prompt-cache invariant

## Files
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression_manual.py`

_Importance: 5 · Confidence: 1_
