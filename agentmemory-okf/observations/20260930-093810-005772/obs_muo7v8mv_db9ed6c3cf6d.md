---
type: Search
title: Located codicon CSS import and component file
description: Desktop app icon font usage investigation in apps/desktop
resource: agentmemory://observation/obs_muo7v8mv_db9ed6c3cf6d
tags: ["codicons", "@vscode/codicons", "CSS import", "icon component", "desktop app UI", "search"]
timestamp: 2026-09-30T14:44:43.252196+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

A grep and file search were run to find how the desktop app uses VS Code codicons. The results show the codicon stylesheet is imported in src/styles.css and a React codicon component lives at src/components/ui/codicon.tsx, with no vendor copy present.

## Facts
- src/styles.css line 5 imports '@vscode/codicons/dist/codicon.css' via @import.
- src/styles.css line 7 comment references titlebar clusters with 24×24 hit targets and 13.9px glyphs, noting codicon.css.
- A codicon component exists at src/components/ui/codicon.tsx.
- No files were listed in src/vendor; the find command returned only src/components/ui/codicon.tsx.
- Command exit code 0 with no errors.

## Concepts
- codicons
- @vscode/codicons
- CSS import
- icon component
- desktop app UI

## Files
- `src/styles.css`
- `src/components/ui/codicon.tsx`

_Importance: 3 · Confidence: 1_
