---
type: Search
title: Search for max_completion_tokens usage and status bar files
description: Grep across model_metadata.py and hermes_cli for status-related modules
resource: agentmemory://observation/obs_munxzef4_a47262e9eb14
tags: ["max_completion_tokens", "model metadata extraction", "status bar", "search"]
timestamp: 2026-09-30T10:08:01.213736+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 3
confidence: 1
---
# Summary

Searched model_metadata.py for max_completion_tokens handling, finding extraction, parsing of Scaleway limits, and error classification. Also identified which hermes_cli modules reference status bar/statusline functionality.

## Facts
- _MAX_COMPLETION_KEYS tuple defined at model_metadata.py:417 contains max_completion_tokens, max_output_tokens, max_tokens
- model_metadata.py:915 reads max_completion_tokens from top_provider with default 4096
- model_metadata.py:942 extracts max_completion_tokens via _extract_first_int using _MAX_COMPLETION_KEYS
- model_metadata.py:1313-1314 parses Scaleway error "max_completion_tokens is limited to N"
- model_metadata.py:1370 and 1416 include max_completion_tokens in error classification patterns
- Status-related modules in hermes_cli: cli_chat_turn_mixin, cli_commands_mixin, cli_footer_split, cli_init_mixin, cli_loops_mixin, cli_modal_mixin, cli_model_switch_mixin, cli_render, cli_session_dock, checkpoints

## Concepts
- max_completion_tokens
- model metadata extraction
- status bar

## Files
- `/Users/davec/.hermes/hermes-agent/agent/model_metadata.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_footer_split.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_render.py`

_Importance: 3 · Confidence: 1_
