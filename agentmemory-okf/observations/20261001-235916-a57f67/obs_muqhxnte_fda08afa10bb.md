---
type: file_write
title: Created Hermes tool-schema analysis script
description: Python utility to estimate tool schema token overhead from Hermes session request dumps
resource: agentmemory://observation/obs_muqhxnte_fda08afa10bb
tags: ["Python script", "token estimation", "Hermes session dumps", "tool schema analysis", "deferred MCP catalog", "tool families", "file_write"]
timestamp: 2026-10-02T05:02:04.751599+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

Created a Python script to estimate per-request tool schema overhead in Hermes session dumps by measuring tool function schemas and the tool_search description. It filters cron dumps, averages across up to 40 requests, and reports tool families. The write succeeded with lint OK.

## Facts
- Wrote /tmp/hermes-verify-fam.py, resolved to /private/tmp/hermes-verify-fam.py, 2277 bytes.
- Script is Python 3 and estimates tokens using len(s)/3.6.
- It reads ~/.hermes/sessions/request_dump_*.json, excludes filenames containing _cron_, sorts by modification time descending, and processes up to 40 interactive request dumps.
- It aggregates tool function schema sizes from each request body's tools list and prints the top 12 average token costs per request.
- It also measures the tool_search description as the deferred MCP catalog and groups tools into families including kanban_*, bfl_flux3_*, desktop_ui/*, browser_vault_*, memory, delegation, and skills.
- Write result reported verified true, lint status ok, and dirs_created true.

## Concepts
- Python script
- token estimation
- Hermes session dumps
- tool schema analysis
- deferred MCP catalog
- tool families

## Files
- `/tmp/hermes-verify-fam.py`
- `/private/tmp/hermes-verify-fam.py`

_Importance: 4 · Confidence: 1_
