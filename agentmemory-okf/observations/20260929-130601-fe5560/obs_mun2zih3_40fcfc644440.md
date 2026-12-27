---
type: FileRead
title: Inspect prompt submit tail in methods_prompt.py
description: Lines 660-721 around turn isolation and inline fallback
resource: agentmemory://observation/obs_mun2zih3_40fcfc644440
tags: ["submit turn flow", "turn isolation", "compute host dispatch", "session persistence", "agent build lifecycle", "fileread"]
timestamp: 2026-09-29T19:40:18.372183+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 6
confidence: 1
---
# Summary

This section shows the post-lock-in submit flow for prompt turns, including isolated compute-host dispatch and inline fallback behavior. It also confirms agent build startup, background turn execution, and the clipboard paste helper in the same file.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- After _lock_in_submit_turn, turn_isolation dispatches to _submit_prompt_to_compute_host with display_kind and display_metadata.
- If compute-host dispatch succeeds, survivor_fields are merged into its result before returning.
- If dispatch fails, the code falls back inline and logs a warning with the session id and error message.
- Inline path calls _persist_session_row_for_submit, captures staged_user, restarts or starts the agent build, then starts a daemon thread running _run_after_agent_ready.
- The method returns _ok with status streaming plus survivor_fields.
- clipboard.paste method increments session image_counter, creates a timestamped clip image path, and saves clipboard image.

## Concepts
- submit turn flow
- turn isolation
- compute host dispatch
- session persistence
- agent build lifecycle

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 6 · Confidence: 1_
