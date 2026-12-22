---
type: CommandRun
title: SSH file existence check on pro.local
description: Remote ls of .hermes files via terminal tool
resource: agentmemory://observation/obs_mu9o9pkd_2f56e60e7591
tags: ["SSH remote file verification", "kilo-usage plugin", ".hermes configuration", "remote deployment check", "commandrun"]
timestamp: 2026-09-20T10:27:19.595813+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

An SSH command was executed against pro.local to verify the presence of key .hermes files. The remote host is reachable, but kilo_usage.py and plugin.js are missing, while .env, active_sessions.json, and state.db are present. This indicates the kilo-usage plugin/script may not be deployed to pro.local.

## Facts
- SSH connection to pro.local succeeded and printed "pro OK"
- ~/.hermes/.env exists (25540 bytes, mode 600)
- ~/.hermes/runtime/active_sessions.json exists (323 bytes)
- ~/.hermes/state.db exists (8327168 bytes)
- ~/.hermes/scripts/kilo_usage.py does not exist
- ~/.hermes/desktop-plugins/kilo-usage/plugin.js does not exist
- Command ran with 15s timeout, workdir /Users/davec/.hermes, exit_code 0

## Concepts
- SSH remote file verification
- kilo-usage plugin
- .hermes configuration
- remote deployment check

## Files
- `/Users/davec/.hermes`
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/runtime/active_sessions.json`
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/scripts/kilo_usage.py`
- `/Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js`

_Importance: 5 · Confidence: 1_
