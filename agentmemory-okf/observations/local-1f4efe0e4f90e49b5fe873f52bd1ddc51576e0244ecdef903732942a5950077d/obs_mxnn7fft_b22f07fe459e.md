---
type: file_edit
title: Update session identity and token retrieval logic
description: Refactoring session lookup to handle multiple session ID formats
resource: agentmemory://observation/obs_mxnn7fft_b22f07fe459e
tags: ["SQLite session management", "ID normalization", "Token usage tracking", "Session identity", "file_edit"]
timestamp: 2026-12-14T19:05:27.017517+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 6
confidence: 1
---
# Summary

The session lookup functions were modified to be more robust by checking both the full lease ID and the truncated conversation ID. This ensures that model usage and token statistics are correctly retrieved even when the session ID format varies between tables.

## Facts
- Added logic to handle both full runtime lease IDs (e.g., agent:main:local:dm:local-<hash>) and bare conversation IDs (local-<hash>).
- Updated `get_session_identity` to return `model`, `billing_provider`, and `billing_base_url` from `session_model_usage` or `sessions` tables.
- Updated `get_session_tokens` to aggregate `input_tokens` and `output_tokens` using `SUM` for the provided session IDs.
- Both functions now use `IN` clauses with multiple possible ID variations to ensure data is found regardless of the ID format used.

## Concepts
- SQLite session management
- ID normalization
- Token usage tracking
- Session identity

## Files
- `unspecified_path`

_Importance: 6 · Confidence: 1_
