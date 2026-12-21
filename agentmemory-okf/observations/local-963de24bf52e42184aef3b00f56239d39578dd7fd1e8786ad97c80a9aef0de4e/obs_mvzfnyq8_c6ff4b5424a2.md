---
type: file_edit
title: Patch unfinished session audit script to filter noise
description: Three edits applied to /Users/davec/.hermes/scripts/unfinished_session_audit.py
resource: agentmemory://observation/obs_mvzfnyq8_c6ff4b5424a2
tags: ["Hermes session auditing", "auxiliary LLM call prompts", "Python script patching", "file_edit"]
timestamp: 2026-11-02T15:48:11.021950+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 4
confidence: 1
---
# Summary

The audit script was patched to avoid flagging machine-generated auxiliary prompts and empty one-message sessions as unfinished work. These changes improve the accuracy of the session audit by filtering Hermes internal call prompts and abandoned one-offs.

## Facts
- Used hermes_tools.patch to apply three edits to /Users/davec/.hermes/scripts/unfinished_session_audit.py; all succeeded.
- Added AUX_PROMPT_PREFIXES tuple containing "Write a single concise git commit message", "Reply with exactly the token", and "Reply with token".
- Updated is_noise so content starting with any auxiliary prompt prefix is treated as noise and skipped.
- Added a check that continues when message count (mc or 0) is less than or equal to 1, treating single-message sessions as abandoned one-offs.

## Concepts
- Hermes session auditing
- auxiliary LLM call prompts
- Python script patching

## Files
- `/Users/davec/.hermes/scripts/unfinished_session_audit.py`

_Importance: 4 · Confidence: 1_
