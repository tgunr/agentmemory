---
type: FileRead
title: Read hermes config.yaml lines 158-182
description: read_file tool with offset=158, limit=25 on /home/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mxuy81un_6266caea2e2f
tags: ["hermes config", "command allowlist", "memory compression settings", "config file reading", "fileread"]
timestamp: 2026-12-19T21:48:15.071560+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

Read a partial section of the Hermes configuration file covering the command_allowlist and compression settings. The file is large (1261 lines) and the read was truncated, indicating more configuration remains beyond line 182. This reveals which operations are permitted and how memory compression is configured for the agent system.

## Facts
- File path: /home/davec/.hermes/config.yaml
- Total lines: 1261, file size: 31454 bytes
- Read lines 158-182, truncated; hint says use offset=183 to continue
- command_allowlist includes: cua:click:background, cua:double_click:background, cua:key:background, cua:scroll:background, cua:set_value:background, cua:type:background, cua:type:foreground, execute_code, hermes update, overwrite project env/config file, script execution via -e/-c flag, script execution via heredoc, shell command via -c/-lc flag
- Compression settings: codex_app_server_auto=native, codex_gpt55_autoraise=true, codex_responses_compact_threshold=200000, codex_responses_native=false, enabled=true, idle_compact_after_seconds=0, max_attempts=3, min_tail_user_messages=1, proactive_prune_min_reclaim_tokens=4096, proactive_prune_min_result_chars=8000
- Read status: ok, no error, duration 267ms

## Concepts
- hermes config
- command allowlist
- memory compression settings
- config file reading

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
