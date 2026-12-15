---
type: CommandRun
title: Post-tool-call hook triggered
description: A post_tool_call system hook was triggered. No specific tool execution details, outputs, or observation payloads were included in the input to compress.
resource: agentmemory://observation/obs_mwtav4gm_080339b64bbb
tags: ["tool call metadata", "system-hook", "commandrun"]
timestamp: 2026-11-23T13:26:52.243437+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 1
confidence: 0.9
---
# Summary

The command triggered a post_tool_call hook but failed to provide necessary execution details, resulting in incomplete observations. Only metadata about a tool call was available, preventing proper compression. The system-hook event was logged but without actionable data.

## Facts
- Command used a secret (REDACTED_SECRET)
- Output included metadata but lacked tool execution details

## Concepts
- tool call metadata
- system-hook

## Files
- `http://127.0.0.1:3111/agentmemory/observations`

_Importance: 1 · Confidence: 0.9_
