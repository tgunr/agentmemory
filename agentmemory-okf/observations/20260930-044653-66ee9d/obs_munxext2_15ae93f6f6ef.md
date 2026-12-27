---
type: Search
title: Inspected branch-thread parser and compressor entry point
description: Grep results for parse_branch_args and context compression
resource: agentmemory://observation/obs_munxext2_15ae93f6f6ef
tags: ["slash command parsing", "branch thread", "context compression", "search"]
timestamp: 2026-09-30T09:52:06.563796+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 2
confidence: 1
---
# Summary

The inspection confirmed the branch-thread argument parser and platform-specific parent resolution behavior, plus the location of the context compressor's compress method. No code was changed.

## Facts
- parse_branch_args is defined in /Users/davec/.hermes/hermes-agent/gateway/slash_commands_branch_thread.py at line 22.
- parse_branch_args treats a leading --here flag as stay_here=True and returns the remaining text as title.
- branch_thread_parent returns a parent chat/room id for supported platforms, with special handling for Discord threads and DMs.
- ContextCompressor.compress is defined in /Users/davec/.hermes/hermes-agent/agent/context_compressor.py at line 5384.

## Concepts
- slash command parsing
- branch thread
- context compression

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands_branch_thread.py`
- `/Users/davec/.hermes/hermes-agent/agent/context_compressor.py`

_Importance: 2 · Confidence: 1_
