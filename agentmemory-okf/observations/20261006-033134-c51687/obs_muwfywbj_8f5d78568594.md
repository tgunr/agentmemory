---
type: CommandRun
title: Probed Hermes WebSocket projects.tree API
description: Python websockets request to local gateway returned project and session tree JSON
resource: agentmemory://observation/obs_muwfywbj_8f5d78568594
tags: ["Hermes WebSocket API", "JSON-RPC 2.0", "projects.tree", "Python websockets", "session metadata", "commandrun"]
timestamp: 2026-10-06T08:53:40.253501+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 3
confidence: 1
---
# Summary

The probe successfully queried the local Hermes gateway and returned structured project/session data, confirming the WebSocket JSON-RPC interface and exposing recent session metadata. This is useful for understanding API responses for automation or debugging.

## Facts
- Executed Python code using the websockets library to connect to ws://127.0.0.1:54906/api/ws with an auth token loaded from a local file.
- Sent JSON-RPC 2.0 request with id probe-1 and method projects.tree and empty params, skipping notification frames until a matching response arrived.
- Response result was a dict containing a projects array; the first project had id __no_project__, label Home, path null, sessionCount 27, totalTokens 22841286, and totalCostUsd -3156720.96695425.
- Home preview sessions included 20261006_025135_6b8442 titled Reduce chatty responses and duplicate conclusions, with 90 messages, 45 tool calls, 1553368 input tokens, 52936 output tokens, model kilo-auto/efficient, and is_active false.
- Another preview session 20261005_012759_d8e5b3 titled Compare kilo/auto-free and MOA/Free had 211 messages, 113 tool calls, and model kilo-auto/free.
- A second project p_de24ddd0 labeled WebSite had path /Volumes/www, sessionCount 2, totalTokens 104229, and totalCostUsd 0.0; output was truncated after its repo/group details.

## Concepts
- Hermes WebSocket API
- JSON-RPC 2.0
- projects.tree
- Python websockets
- session metadata

_Importance: 3 · Confidence: 1_
