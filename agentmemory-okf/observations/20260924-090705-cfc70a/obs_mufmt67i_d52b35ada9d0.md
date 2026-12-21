---
type: Search
title: Search for prompt_submit and bang patterns in methods_prompt.py
description: File glob: methods_prompt.py in ~/.hermes/hermes-agent/tui_gateway
resource: agentmemory://observation/obs_mufmt67i_d52b35ada9d0
tags: ["file search", "pattern matching", "prompt_submit", "bang shell", "search"]
timestamp: 2026-09-24T14:33:05.452945+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

A file search was conducted in methods_prompt.py looking for submit-related and bang-shell function definitions. Results showed hosted room submit validation logic (_hosted_submit_error with _HOSTED_TASK_FIELDS) and history truncation code (_row_ids_of, _truncate_history_for_submit), but output was truncated with 52 total matches indicating more results remain.

## Facts
- Pattern searched: def prompt_submit|def.*submit|is_bang|parse_bang|run_bang|bang_shell
- Matched file: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Relevant lines include: 187-199 (_hosted_submit_error validation, _HOSTED_TASK_FIELDS set), 352-356 (_row_ids_of, _truncate_history_for_submit)
- Total match count: 52, results truncated at 20 with offset available
- Match format: path-grouped with indented line: content rows

## Concepts
- file search
- pattern matching
- prompt_submit
- bang shell

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 3 · Confidence: 1_
