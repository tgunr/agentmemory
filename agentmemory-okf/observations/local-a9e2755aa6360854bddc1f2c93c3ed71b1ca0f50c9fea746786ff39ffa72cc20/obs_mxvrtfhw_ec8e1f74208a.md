---
type: CommandRun
title: Profile agent rejected Hermes WebUI network preference
description: Tool "pa" operation "profile" failed with ValueError on raw message body restriction
resource: agentmemory://observation/obs_mxvrtfhw_ec8e1f74208a
tags: ["profile preferences", "network configuration", "Hermes WebUI", "IP binding", "commandrun"]
timestamp: 2026-12-20T11:36:41.394664+00:00
source: agentmemory
session_id: local-a9e2755aa6360854bddc1f2c93c3ed71b1ca0f50c9fea746786ff39ffa72cc20
importance: 5
confidence: 1
---
# Summary

The profile agent attempted to remember a user-stated preference about Hermes WebUI's network binding but rejected it because the raw message body violated profile field restrictions. The preference described Hermes WebUI running on the mini at 10.1.2.7 on 0.0.0.0:9120 rather than localhost-only. This highlights a policy constraint preventing storage of raw network details in profile preferences.

## Facts
- Hermes WebUI runs on the mini at 10.1.2.7 listening on all interfaces 0.0.0.0:9120, not just 127.0.0.1:9120
- Profile agent rejected storing the preference: unsupported profile fields, raw message bodies and credentials prohibited
- Tool output: [TOOL_ERROR] Tool execution failed: ValueError: unsupported profile fields (raw message bodies and credentials are prohibited)
- Preference metadata: identity owner, kind preference, source said, action remember

## Concepts
- profile preferences
- network configuration
- Hermes WebUI
- IP binding

_Importance: 5 · Confidence: 1_
