---
type: Search
title: Kilo Code compaction model configuration in kilo.jsonc
description: Web search on which model Kilo Code uses for context compaction/summarization
resource: agentmemory://observation/obs_mujt1du2_e9382675dc21
tags: ["Kilo Code", "kilo.jsonc", "context compaction", "compaction model", "summarization", "model selection", "small model", "search"]
timestamp: 2026-09-27T12:38:30.982901+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

Searched to determine which model Kilo Code uses for context compaction summarization. Results confirm a dedicated Compaction model setting exists that can be overridden in kilo.jsonc or chosen in Settings → Models, defaulting to the parent/chat model when unset. This is useful for configuring a smaller/cheaper model for summarization.

## Facts
- Kilo Code's Compaction model is the model used to summarize context during compaction/summarization.
- If the compaction model is left unset, it inherits the model of the parent agent session (or the chat model) currently in use.
- In VS Code, the compaction model is chosen under Settings → Models (Compaction section, also linked from Settings → Context).
- A dedicated compaction agent can be configured in kilo.jsonc.
- Compaction can be disabled; Kilo uses context to detect when the conversation exceeds the model's window and needs summarizing.
- Autocomplete model is a separate setting used for inline code completions.

## Concepts
- Kilo Code
- kilo.jsonc
- context compaction
- compaction model
- summarization
- model selection
- small model

## Files
- `kilo.jsonc`

_Importance: 4 · Confidence: 1_
