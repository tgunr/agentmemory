---
type: Error
title: Malformed computer_use action triggers unknown action error
description: cmd+alt+i key press to Hermes app failed due to garbled input format
resource: agentmemory://observation/obs_mtd8dwvw_5e0d7f33b8b2
tags: ["computer_use tool", "malformed input", "key press automation", "error"]
timestamp: 2026-08-28T17:34:04.217366+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A computer_use tool invocation failed because the action parameter was garbled with embedded XML-like tags instead of valid key press syntax. The intended operation was to send cmd+alt+i to the Hermes app, but the tool rejected the malformed input and returned an unknown action error.

## Facts
- Tool: computer_use with hook post_tool_call
- Intended action: send cmd+alt+i keys to Hermes application
- Input was malformed, containing tool_sep, arg_key, and arg_value XML-like tags
- Error returned: unknown action 'key<tool_sep:6124c78e>\n<arg_key:6124c78e>app</arg_key:6124c78e>\n<arg_value:6124c78e>hermes'

## Concepts
- computer_use tool
- malformed input
- key press automation

_Importance: 4 · Confidence: 1_
