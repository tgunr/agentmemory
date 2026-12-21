---
type: FileRead
title: Read Hermes config defaults for media trust, API server, streaming, sessions
description: Inspected lines 2170-2225 of hermes_cli/config_defaults.py via sed
resource: agentmemory://observation/obs_mxuwmq5t_df3dc70b9d00
tags: ["Hermes agent configuration defaults", "config_defaults.py", "media trust recent files", "API server concurrency limits", "OpenAI-compatible API", "token streaming", "session pruning", "state.db", "fileread"]
timestamp: 2026-12-19T21:03:40.529798+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 3
confidence: 1
---
# Summary

The agent read a section of Hermes agent configuration defaults covering media-file trust, the OpenAI-compatible API server, real-time token streaming, and session database pruning. The defaults are conservative: recent-file trust is bounded to a 600-second window, API concurrency is capped at 10, streaming and auto-pruning are both disabled by default. This is relevant for understanding gateway behavior, resource limits, and safe configuration changes.

## Facts
- Media trust defaults: trust_recent_files=True and trust_recent_files_seconds=600; bridged to HERMES_MEDIA_TRUST_RECENT_FILES and HERMES_MEDIA_TRUST_RECENT_SECONDS; only consulted when strict is true and system paths remain blocked.
- api_server.max_concurrent_runs defaults to 10; excess requests to /v1/chat/completions, /v1/responses, and /v1/runs get HTTP 429 plus Retry-After; 0 means no cap.
- api_server.history_tool_output_max_chars defaults to 0, meaning tool outputs are stored verbatim; a cap limits each tool output and tool-call argument string in /v1/responses history for previous_response_id chaining.
- streaming.enabled defaults to False; transport defaults to "auto"; edit_interval=0.8 seconds; buffer_threshold=24 chars; cursor is the block glyph; fresh_final_after_seconds=0.0.
- Streaming is off by default because progressive edits cost extra API calls; enables native drafts for Telegram DMs/Bot API 9.5+, edits elsewhere for Discord/Slack/Matrix/Telegram groups.
- sessions.auto_prune defaults to False; pruning removes ended sessions based on retention_days, run about once per min_interval_hours at CLI/gateway/cron startup; open, pinned, or mid-turn sessions are never deleted.
- While config.yaml has no auto_prune key, hermes_cli/prune_advisor.py asks once when the disk holding state.db runs low, and either answer writes the key.

## Concepts
- Hermes agent configuration defaults
- config_defaults.py
- media trust recent files
- API server concurrency limits
- OpenAI-compatible API
- token streaming
- session pruning
- state.db

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 3 · Confidence: 1_
