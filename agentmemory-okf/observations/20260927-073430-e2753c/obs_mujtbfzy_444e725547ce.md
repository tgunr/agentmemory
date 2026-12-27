---
type: discovery
title: Kilo Code compaction and model configuration docs
description: Fetched kilo.ai docs on context condensing and model selection using curl
resource: agentmemory://observation/obs_mujtbfzy_444e725547ce
tags: ["context compaction", "kilo.jsonc", "compaction model", "small_model", "anchored summary", "token threshold", "Kilo Code", "discovery"]
timestamp: 2026-09-27T12:46:20.345289+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 6
confidence: 1
---
# Summary

A terminal command fetched two Kilo AI documentation pages about context condensing and model selection. The pages describe kilo.jsonc compaction settings, anchored-summarization behavior, a dedicated compaction model, and the roles and fallback logic of the main and small models. This clarifies how automatic context management is configured in Kilo Code.

## Facts
- Compaction is configured in kilo.jsonc under a compaction object with auto (enable/disable automatic compaction), threshold_percent (e.g. 80), prune (remove old tool outputs), tail_turns (recent user turns kept verbatim), preserve_recent_tokens (token budget for recent tail), and reserved (headroom, min(20000, model_max_output_tokens)).
- Compaction produces an anchored summary covering session goal, constraints and preferences, progress and key decisions/next steps, critical context, and relevant files/directories, replacing older history while keeping the most recent turns verbatim when they fit.
- A dedicated compaction model can be set with agent.compaction.model in kilo.jsonc (example anthropic/claude-haiku-4-5); if unset, the current session model is used, and the setting applies to both automatic and manual compaction.
- The main model handles coding, chat, reasoning, todo-list generation, and context compaction when no compaction model is set.
- The small model is used for session title generation, commit message generation, and prompt enhancement, configured via the small_model key in kilo.jsonc or the Small Model field on Settings → Models.
- If small_model is unset, Kilo resolves it by finding a small/cheap variant on the current provider (e.g. Haiku on Anthropic, Flash on Gemini), falling back to kilo-auto/small if the Kilo Gateway provider is authenticated, and reusing the main model if not authenticated to the Kilo Gateway.

## Concepts
- context compaction
- kilo.jsonc
- compaction model
- small_model
- anchored summary
- token threshold
- Kilo Code

_Importance: 6 · Confidence: 1_
