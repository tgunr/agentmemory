---
type: CommandRun
title: Located WebUI frontend assets in ~/hermes-webui/static
description: Checked for built frontend dirs and todo/kanban references.
resource: agentmemory://observation/obs_msg53xqb_47ba4d1502c8
tags: ["WebUI static assets", "frontend build output directories", "todo kanban references", "JavaScript frontend", "commandrun"]
timestamp: 2026-08-05T13:45:55.653575+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 3
confidence: 1
---
# Summary

A terminal exploration of ~/hermes-webui found the frontend as static assets under static/, with ui.js as the main UI script. No dist, build, or public directories were reported, so the check did not identify a built frontend bundle directory. A recursive grep for todo or kanban matched multiple static JS/CSS/HTML files, indicating these terms appear in the frontend.

## Facts
- Command ran in ~/hermes-webui and found a static directory; ./static/ui.js is the UI script.
- No dist, build, or public directories were reported, so no built frontend bundle directory was detected by this check.
- The static directory listing was truncated by head and included __init__.py, apple-touch-icon.png, assistant_turn_anchors.js, boot.js, commands.js, extension_settings.js, and favicon image files.
- Case-insensitive recursive grep for todo or kanban in static matched static/icons.js, boot.js, ui.js, index.html, sessions.js, workspace.js, panels.js, style.css, outline.js, and i18n.js.

## Concepts
- WebUI static assets
- frontend build output directories
- todo kanban references
- JavaScript frontend

## Files
- `~/hermes-webui/static/ui.js`
- `~/hermes-webui/static/index.html`
- `~/hermes-webui/static/style.css`
- `~/hermes-webui/static/boot.js`

_Importance: 3 · Confidence: 1_
