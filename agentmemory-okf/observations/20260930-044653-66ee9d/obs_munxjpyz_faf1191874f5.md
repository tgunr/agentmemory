---
type: CommandRun
title: keep_last semantics located in slash_commands_session.py
description: Grep found keep_last used in compress preview reply logic
resource: agentmemory://observation/obs_munxjpyz_faf1191874f5
tags: ["keep_last", "compression preview", "slash commands session", "hermes-agent gateway", "commandrun"]
timestamp: 2026-09-30T09:55:49.669586+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

A grep search located keep_last parameter handling in the slash commands session gateway module. The parameter flows from request.keep_last into _compress_preview_reply and summarize_compress_preview, governing the "here [N]" keep-last-N-turns compression behavior. This confirms where keep_last semantics are implemented for compression preview.

## Facts
- File: /Users/davec/.hermes/hermes-agent/gateway/slash_commands_session.py
- Line 71: def _compress_preview_reply(history, partial: bool, keep_last, focus_topic, agg_note: str) -> str
- Line 78: report = summarize_compress_preview(pv_msgs, partial, keep_last, focus_topic, ...)
- Line 519: return _compress_preview_reply(history, request.partial, request.keep_last, request.focus_topic, _agg_note)
- keep_last controls "here [N]" keep-last-N-turns compression semantics

## Concepts
- keep_last
- compression preview
- slash commands session
- hermes-agent gateway

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands_session.py`

_Importance: 5 · Confidence: 1_
