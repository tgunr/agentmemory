---
type: file_edit
title: Added provider usage fields to session contract in common.py
description: tui_gateway/contracts/common.py patch applied successfully
resource: agentmemory://observation/obs_mu9igot6_a11dba450b72
tags: ["Python type hints", "contract models", "provider usage metering", "kilo credits", "file_edit"]
timestamp: 2026-09-20T07:44:47.509705+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A patch added two optional string fields (provider_usage and provider_usage_url) to a session contract class in common.py, with documentation comments explaining they carry paid-provider balance readouts from a cron-collected usage feed and are omitted for free/local-model sessions.

## Facts
- Added `provider_usage: str | None` field
- Added `provider_usage_url: str | None` field
- Fields populated by `tui_gateway/server.py::_get_usage` from cron collector feed `scripts/kilo_usage_status.json`
- Fields omitted entirely for free/local-model sessions
- File modified: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/common.py
- Lint status: ok

## Concepts
- Python type hints
- contract models
- provider usage metering
- kilo credits

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/common.py`

_Importance: 5 · Confidence: 1_
