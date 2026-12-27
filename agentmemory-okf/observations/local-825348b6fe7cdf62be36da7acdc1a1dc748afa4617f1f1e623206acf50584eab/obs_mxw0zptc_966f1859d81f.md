---
type: Error
title: Escape-drift error during Swift file edit
description: post_tool_call hook reported serialization artifact in edit_tool call
resource: agentmemory://observation/obs_mxw0zptc_966f1859d81f
tags: ["file edit", "escape drift", "Swift struct", "tool call serialization", "error"]
timestamp: 2026-12-20T15:53:31.248519+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook returned an escape-drift error for a Swift file edit. The edit attempted to add a checksKey property and Kilo provider case to a Route struct, but the old_string/new_string contained spurious backslash-escaped quotes that did not match the actual file content, indicating a serialization artifact. The edit must be retried with unescaped quotes after re-reading the file.

## Facts
- Tool call failed with is_error: true, status: "error"
- Error: Escape-drift detected — old_string/new_string contained literal '\\\\\"' but matched file region did not
- Cause identified as tool-call serialization artifact where a quote was prefixed with spurious backslash
- Attempted edit added `checksKey: Bool = true` to Route struct and `hasFreeCheck(provider:)` static method
- New Kilo provider case added with checksKey: false; base https://api.kilo.ai/api/gateway
- Existing providers: OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek
- File path truncated: /Users/davec/Work/fre...
- tool_call_id: call_99908503b0c5
- task_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
- Suggested fix: re-read file and pass old_string/new_string without backslash-escaping quote characters

## Concepts
- file edit
- escape drift
- Swift struct
- tool call serialization

## Files
- `/Users/davec/Work/fre...`

_Importance: 5 · Confidence: 1_
