---
type: discovery
title: desktop_preview tool schema discovered via tool_describe
description: post_tool_call hook output describing preview pane capabilities
resource: agentmemory://observation/obs_mxyp3rfc_0b3b85aa6f91
tags: ["desktop_preview", "preview pane", "tool schema discovery", "discovery"]
timestamp: 2026-12-22T12:44:03.096239+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

The agent invoked tool_describe on desktop_preview to learn its interface. The tool manages a chat-side preview pane that can open URLs, localhost servers, or HTML file paths (live-rendered, current window only), close the pane or individual tabs, and read paged rendered text or file identity. This discovery enables future use of the preview pane for displaying web content or files alongside chat.

## Facts
- Tool name: desktop_preview
- Supported actions: open, close, read
- open accepts web URL, localhost dev server, or file path (HTML renders live); current window only
- close dismisses whole pane or one tab via url
- read returns {kind, url, title, text, start, end, total_chars}; browser tab text is rendered visible text paged with start/count char offsets; file tab returns identity only
- duration_ms: 4636; status: ok; error_message: null

## Concepts
- desktop_preview
- preview pane
- tool schema discovery

_Importance: 3 · Confidence: 1_
