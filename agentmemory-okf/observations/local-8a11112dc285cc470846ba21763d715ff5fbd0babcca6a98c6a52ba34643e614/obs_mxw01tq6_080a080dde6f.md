---
type: CommandRun
title: Read workspace-controls.tsx project selector component
description: Terminal sed command viewed lines 120-280 of React component
resource: agentmemory://observation/obs_mxw01tq6_080a080dde6f
tags: ["React DropdownMenu component", "workspace project selector", "TypeScript desktop app", "commandrun"]
timestamp: 2026-12-20T15:27:10.014894+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 3
confidence: 1
---
# Summary

A terminal command read source code from workspace-controls.tsx, revealing a React component that implements a workspace project selector dropdown. The component handles project switching, home session toggling, and directory picking within a desktop chat application, using Radix UI DropdownMenu and custom icons.

## Facts
- Command executed: cd ~/.hermes/hermes-agent/apps/desktop/src; sed -n 120,280p app/chat/composer/workspace-controls.tsx
- Component renders a DropdownMenu pill button for workspace/project selection
- Supports switching between home session and pickable projects (up to 8 shown)
- Uses selectDesktopPaths for directory picker with onChangeCwd callback
- Calls refreshProjectTree and scanAndRecordRepos when menu opens with no projects
- UI uses Codicon home icon, FolderOpen icon, ChevronDown, and Radix DropdownMenu primitives
- Call completed successfully with no error (duration_ms: 120)

## Concepts
- React DropdownMenu component
- workspace project selector
- TypeScript desktop app

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/workspace-controls.tsx`

_Importance: 3 · Confidence: 1_
