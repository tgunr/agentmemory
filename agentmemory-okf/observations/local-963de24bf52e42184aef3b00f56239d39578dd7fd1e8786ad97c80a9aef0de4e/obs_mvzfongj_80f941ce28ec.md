---
type: discovery
title: tool_describe returned schemas for three desktop tools
description: Post-tool-call observation for read_window_below, desktop_preview, focus_pane
resource: agentmemory://observation/obs_mvzfongj_80f941ce28ec
tags: ["tool schema discovery", "desktop window management", "preview pane", "Hermes desktop", "discovery"]
timestamp: 2026-11-02T15:48:43.068661+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 3
confidence: 1
---
# Summary

The agent invoked tool_describe to fetch parameter schemas for three desktop interaction tools. These tools provide window enumeration behind Hermes, a live preview pane for URLs/files, and pane focus switching, enabling desktop context awareness without capturing screen pixels.

## Facts
- read_window_below: identifies the app window behind the Hermes desktop window; returns {window: {app, title, bounds, id}, frontmost, platform}; title may be empty with a note; metadata only, never captures pixels
- desktop_preview: open/close/read a preview pane beside chat; supports web URLs, localhost dev servers, or file paths (HTML renders live); read returns {kind, url, title, text, start, end, total_chars} with char-offset paging
- focus_pane: reveals a desktop pane among chat, files, terminal, review (git diff), or sessions

## Concepts
- tool schema discovery
- desktop window management
- preview pane
- Hermes desktop

_Importance: 3 · Confidence: 1_
