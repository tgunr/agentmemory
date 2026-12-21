---
type: Search
title: Tool search found desktop_ui preview tools
description: Searched "desktop preview open url" across 3368 available tools
resource: agentmemory://observation/obs_mx8yyqxw_496a72b1aa9e
tags: ["desktop preview", "desktop_ui plugin", "tool discovery", "preview pane", "element refs", "UI automation", "search"]
timestamp: 2026-12-04T12:38:04.772642+00:00
source: agentmemory
session_id: local-fb7ec01b0e4b08eccaba5c417cd606fac7d4b2920058476ead264d48d6bd3a9e
importance: 3
confidence: 1
---
# Summary

A tool_search for "desktop preview open url" discovered the desktop_ui plugin's four preview-related tools: desktop_preview (open/close/read), focus_pane (switch panes), drive_preview (interact with the previewed page), and annotate_preview (highlight elements). These are relevant whenever the task involves opening a URL or file in a desktop preview pane or driving the page UI via element refs.

## Facts
- Query "desktop preview open url" returned 4 matches: desktop_preview, focus_pane, drive_preview, annotate_preview
- All four come from the desktop_ui plugin (source: plugin)
- desktop_preview opens/closes/reads the preview pane beside chat; required param: action; can show a web URL (bare domains fine), localhost dev server, or file path (HTML renders live); opens for current window only
- desktop_preview read returns {kind, url, title, text, start, end, total_chars}; Browser tab text is the rendered visible text, paged by start/count char offsets; file tabs answer identity only
- focus_pane shows chat, files, terminal, review (git diff) or sessions panes; required param: pane; use desktop_preview for URLs/files
- drive_preview drives the desktop preview pane page: log in, fill forms, click through flows; required param: action; must start with action='elements' to inventory clickable/typable things as refs (e.g. 'btn-sign-in') with role/label/value; act by ref not guessed selectors
- drive_preview refs survive re-renders and die only on navigation; after first full inventory, actions return a DELTA with 'added' in full, 'changed' as ref + moved fields, 'removed' omitted
- annotate_preview highlights preview-pane elements using refs from drive_preview action='elements'; add outlines one element with optional short label, hold freezes the whole visible field, remove/clear take marks down; marks follow elements on scroll and clear on navigation
- Search completed in 625ms with status ok and no error

## Concepts
- desktop preview
- desktop_ui plugin
- tool discovery
- preview pane
- element refs
- UI automation

_Importance: 3 · Confidence: 1_
