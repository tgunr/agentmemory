---
type: CommandRun
title: BrowserUseBrowserProvider failed: no CDP endpoint
description: post_tool_call hook attempted to drive a cloud browser via Browser Use mode
resource: agentmemory://observation/obs_mti7rlt4_970e101ce092
tags: ["Browser Use mode", "CDP endpoint", "browser automation", "commandrun"]
timestamp: 2026-09-01T05:15:34.309121+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 2
confidence: 1
---
# Summary

An attempt to programmatically browse Abacus help docs for chat export failed because the BrowserUseBrowserProvider did not expose a CDP endpoint, preventing Browser Use mode from controlling the browser. The error instructs to use built-in browser tools instead.

## Facts
- Tool: browser_exec
- Code attempted to open https://abacus.ai/help/search/?q=export+chats using new_tab() and wait_for_load()
- Error: Cloud browser provider BrowserUseBrowserProvider returned no CDP endpoint, so Browser Use mode cannot drive it
- Suggested fix: switch to the built-in browser tools for this provider

## Concepts
- Browser Use mode
- CDP endpoint
- browser automation

## Files
- `https://abacus.ai/help/search/?q=export+chats`

_Importance: 2 · Confidence: 1_
