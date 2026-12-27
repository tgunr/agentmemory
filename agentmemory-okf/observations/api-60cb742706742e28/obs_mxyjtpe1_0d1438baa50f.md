---
type: Search
title: Session search reveals HomeChannel dataclass and API server defaults
description: post_tool_call hook for session_search around message 308600, window 6
resource: agentmemory://observation/obs_mxyjtpe1_0d1438baa50f
tags: ["HomeChannel dataclass", "API server configuration defaults", "session search / scroll window", "Discord chat ID normalization", "search"]
timestamp: 2026-12-22T10:16:15.817938+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 5
confidence: 1
---
# Summary

A session_search returned scroll-window messages from a local session titled "Display key". The messages surface a HomeChannel dataclass with platform/chat_id/name plus optional thread_id, user_id, scope_id, including Discord link normalization and dict serialization. They also reveal API server configuration defaults (host 127.0.0.1, port 8642) and the listen_address function that resolves host/port from overrides or environment variables in gateway/platforms/api_server.py.

## Facts
- Tool: session_search, task_id: api-60cb742706742e28, duration 17ms, status ok, no error
- Session ID: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
- Session meta: December 19, 2026 at 02:53 PM, source local, model subquadratic/subq-savant-1.5, title "Display key"
- HomeChannel dataclass fields: platform, chat_id, name, thread_id (Optional[str]), user_id (Optional[str]), scope_id (Optional[str])
- HomeChannel has __post_init__ normalizing Discord chat IDs via discord_channel_id_from_link, plus to_dict/from_dict serialization
- API server defaults: DEFAULT_HOST = "127.0.0.1", DEFAULT_PORT = 8642 in /home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py
- listen_address(extra) reads host/port from extra dict or env vars API_SERVER_HOST / API_SERVER_PORT, falls back to defaults

## Concepts
- HomeChannel dataclass
- API server configuration defaults
- session search / scroll window
- Discord chat ID normalization

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 5 · Confidence: 1_
