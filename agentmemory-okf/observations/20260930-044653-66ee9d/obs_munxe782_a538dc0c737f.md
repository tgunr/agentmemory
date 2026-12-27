---
type: FileRead
title: Inspect cli_session_mixin.py /branch and undo behavior
description: Read lines 740-860 to understand retry/undo implementation related to /branch
resource: agentmemory://observation/obs_munxe782_a538dc0c737f
tags: ["Python file reading", "Hermes CLI session management", "session rewind", "SessionDB", "undo_last", "/branch", "history truncation", "context compressor", "fileread"]
timestamp: 2026-09-30T09:51:32.111813+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 3
confidence: 1
---
# Summary

The agent read the Hermes CLI session mixin to understand how /branch and undo rewind conversation history. The implementation persists a durable SessionDB rewind before publishing truncated history, soft-deletes audit rows, notifies memory providers, and patches the agent. This clarifies the shared rewind hooks and cache invalidation behavior.

## Facts
- Used execute_code with hermes_tools.read_file on /Users/davec/.hermes/hermes-agent/hermes_cli/cli_session_mixin.py, offset 740, limit 120.
- The inspected code shows retry/undo logic around the /branch-related agent patching and history rewind behavior.
- undo_last(n=1, prefill=True) backs up N user turns by truncating history, soft-deleting rows on disk, and prefilling the composer; it clamps to the oldest turn and returns early when no user message exists.
- SessionDB rows are soft-deleted with active=0 and kept for audit; memory providers receive on_session_switch(rewound=True); the agent is patched like /branch does.
- prefill=False is for programmatic callers such as checkpoint rollback that must not modify the input buffer.
- The retry path sanitizes live content with sanitize_context, extracts text with retryable_user_text, and calls _session_db.rewind_user_turn(session_id, -1, warm_history=warm_history, require_retryable=True) before publishing truncated history.
- Durable rewind failure prints Retry rewind failed and leaves history unchanged; undo failure logs debug and prints Undo failed with history unchanged.
- undo_last uses history_before_user_originated_turn from agent.context_compressor and _user_turn_indices; it updates truncated from outcome.prefix, removed_text from outcome.live_text or prior text, and rewound_rows from outcome.rewound_count.
- After successful durable rewind it calls _publish_truncated_history(truncated, invalidate_prompt=True); a comment says the same hook /branch fires and rewound=True invalidates per-turn document caches.
- Tool output was truncated after roughly line 809, so later undo_last details were not observed.

## Concepts
- Python file reading
- Hermes CLI session management
- session rewind
- SessionDB
- undo_last
- /branch
- history truncation
- context compressor
- agent patching
- memory provider session switch

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_session_mixin.py`

_Importance: 3 · Confidence: 1_
