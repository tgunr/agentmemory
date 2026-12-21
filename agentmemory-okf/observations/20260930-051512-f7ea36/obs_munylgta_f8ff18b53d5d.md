---
type: file_edit
title: Add provider usage fields to TUI contract
description: Edited common.py model fields for provider usage metadata
resource: agentmemory://observation/obs_munylgta_f8ff18b53d5d
tags: ["Python dataclass or model fields", "TUI gateway contracts", "provider usage metadata", "file_edit"]
timestamp: 2026-09-30T10:25:10.748335+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

The patch extended a TUI gateway contract model with two optional string fields for provider usage information and its URL. The edit applied successfully and lint passed. This supports exposing provider usage data in the contract without changing existing fields.

## Facts
- Patch succeeded on /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/common.py
- Added provider_usage: str | None = None after cost_status: str | None = None
- Added provider_usage_url: str | None = None immediately after provider_usage
- Lint status is ok with no output

## Concepts
- Python dataclass or model fields
- TUI gateway contracts
- provider usage metadata

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/common.py`

_Importance: 4 · Confidence: 1_
