---
type: CommandRun
title: drive_preview extracted YouTube UI element tree
description: post_tool_call hook captured drive_preview element enumeration
resource: agentmemory://observation/obs_mxypeo85_a68d87f316d1
tags: ["UI element extraction", "accessibility tree", "drive_preview", "YouTube interface", "commandrun"]
timestamp: 2026-12-22T12:52:32.165002+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

The drive_preview tool was invoked to enumerate all UI elements on a YouTube page, returning an accessibility tree with labels, refs, roles, and selectors. The result included navigation buttons, tabs, channel links, and search controls. The observation payload was truncated after listing dozens of elements, but the call completed successfully in 201ms.

## Facts
- Tool name: drive_preview, action: elements, full: true
- Execution duration: 201ms, status: ok, no errors
- Output contains UI elements with roles: button, a, combobox, tab
- Notable elements include Guide, Search, Create, Notifications, Account menu buttons
- Tab elements include Podcasts, Music, News, AI, Apple, Live, and many others
- Channel links detected: Dream Factory Makerspace, VideoFromSpace
- Tool output was truncated in the observation payload

## Concepts
- UI element extraction
- accessibility tree
- drive_preview
- YouTube interface

## Files
- `drive_preview tool result`

_Importance: 3 · Confidence: 1_
