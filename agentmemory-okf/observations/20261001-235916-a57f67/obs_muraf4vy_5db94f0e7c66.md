---
type: file_edit
title: Patch token_audit.py docstring caveat
description: Updated dump-source guidance in hermes-config-audit skill
resource: agentmemory://observation/obs_muraf4vy_5db94f0e7c66
tags: ["token audit", "request dump debugging", "HERMES_DUMP_REQUESTS", "documentation update", "file_edit"]
timestamp: 2026-10-02T18:19:29.274962+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A successful patch updated the module docstring for scripts/token_audit.py. It clarifies that request dumps are mixed preflight and failure captures, so operators should inspect each dump's reason field before trusting results. It also warns that enabling HERMES_DUMP_REQUESTS stores full requests and should be limited to measurement periods.

## Facts
- skill_manage patched scripts/token_audit.py successfully with one operation applied
- Replaced the old caveat with an explanation that request dumps come from mixed preflight and failure paths
- Preflight dumps occur on every request when HERMES_DUMP_REQUESTS is truthy
- Failure dumps are always written on max_retries_exhausted and non_retryable_client_error paths
- Operators should check the reason field and re-run after config changes plus a session reset
- Enabling dumps writes full request copies, including conversation contents, and grows quickly
- Usage remains token_audit.py for the last 40 dumps or token_audit.py N for the last N dumps

## Concepts
- token audit
- request dump debugging
- HERMES_DUMP_REQUESTS
- documentation update

## Files
- `scripts/token_audit.py`

_Importance: 4 · Confidence: 1_
