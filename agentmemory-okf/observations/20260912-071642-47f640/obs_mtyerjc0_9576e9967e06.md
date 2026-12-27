---
type: FileRead
title: Read kilo_usage.py provider and session helpers
description: Read_file observation of /Users/davec/.hermes/scripts/kilo_usage.py lines 81+; output truncated
resource: agentmemory://observation/obs_mtyerjc0_9576e9967e06
tags: ["Python helper functions", "SQLite read-only access", "runtime lease files", "active session resolution", "model usage telemetry", "token formatting", "cron session exclusion", "fileread"]
timestamp: 2026-09-12T13:15:47.225782+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The read exposed helper logic in kilo_usage.py for formatting provider and model labels, detecting free models, and resolving the active session from runtime leases and SQLite. It also shows how usage display picks the real chat model and billing provider while excluding internal task rows. This is relevant for accurate usage and session reporting.

## Facts
- Read /Users/davec/.hermes/scripts/kilo_usage.py with offset 81 and limit 140; the tool output was truncated before the rest of get_session_tokens was shown.
- provider_label strips and lowercases a provider key and returns PROVIDER_LABELS[key], falling back to the original provider or "Unknown" when provider is None.
- is_free_model treats a model_id as free if it ends with ":free", "/free", or the last five characters are "-free".
- human_tokens formats numbers at least 1_000_000 as X.XM, at least 1_000 as X.Xk, and otherwise as a plain integer string.
- _newest_session_from_db opens STATE_DB read-only with a SQLite URI, selects the id of the newest non-archived, non-hidden session excluding ids like cron_%, ordered by COALESCE(last_activity_at, started_at) descending with LIMIT 1, and returns None on any exception.
- get_active_session_id reads RUNTIME_ACTIVE JSON entries, keeps entries with a session_id whose pid is alive via pid_alive, sorts by started_at or updated_at descending, prefers a non-cron_ live session, then the newest live session, then _newest_session_from_db.
- get_session_identity queries session_model_usage for the session where COALESCE(task, '') is empty, ordered by last_seen descending, to return model and billing_provider; this excludes internal work rows such as compression/approval so a compression side-model is not displayed.
- get_session_identity falls back to the sessions table for model and billing_provider and returns None, None if no row or on exception.
- get_session_tokens starts by selecting SUM(input_tokens) and SUM(output_tokens) from session_model_usage for the session; its docstring says it returns token in/out for the session chat model with a fallback to session totals, but the visible query is truncated.

## Concepts
- Python helper functions
- SQLite read-only access
- runtime lease files
- active session resolution
- model usage telemetry
- token formatting
- cron session exclusion

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 3 · Confidence: 1_
