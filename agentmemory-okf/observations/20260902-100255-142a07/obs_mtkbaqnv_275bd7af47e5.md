---
type: Error
title: Skill patch rejected for bundled apple-notes skill
description: post_tool_call hook via skill_manage
resource: agentmemory://observation/obs_mtkbaqnv_275bd7af47e5
tags: ["MCP apple_mcp__notes search", "AppleScript Notes iteration timeout", "himalaya email search field prefixes", "bundled skill patch protection", "error"]
timestamp: 2026-09-02T16:29:58.262089+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

A skill_manage post_tool_call attempted to patch the bundled 'apple-notes' skill twice and references/himalaya.md once, but the operation was rejected because background curator patches are not allowed for bundled skills. The intended changes documented MCP search best practices for Apple Notes and field-prefix requirements for himalaya email search.

## Facts
- Tool: skill_manage with three patch operations; result success: false
- Error: "Refusing background curator patch for bundled skill 'apple-notes'."
- Patch 1 targeted apple-notes skill, adding MCP search guidance and AppleScript sweep timeout warnings
- Patch 2 targeted apple-notes skill, adding prohibition on osascript note iteration and create-retry logic
- Patch 3 targeted references/himalaya.md, expanding email search docs with field-prefix requirements and apple-mail fallback
- apple-mcp `search` is preferred over `repeat with n in notes` AppleScript sweep, which hangs (60s+, exit 124) on large libraries
- himalaya `envelope list` requires field-prefixed queries; bare terms produce parse errors

## Concepts
- MCP apple_mcp__notes search
- AppleScript Notes iteration timeout
- himalaya email search field prefixes
- bundled skill patch protection

## Files
- `references/himalaya.md`
- `apple-notes`

_Importance: 5 · Confidence: 1_
