---
type: CommandRun
title: Grep search for editor references across codebase
description: Searched TypeScript, TSX, and Python files in desktop app, CLI, TUI gateway, and web src
resource: agentmemory://observation/obs_mxyhbfqp_0afcfe8450a7
tags: ["grep search", "editor references", "TypeScript", "React components", "commandrun"]
timestamp: 2026-12-22T09:06:04.273863+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

A recursive grep search was run to locate all references to "editor" across the Hermes codebase, filtering out VS Code/Codicon/Monaco and import-only matches. The search returned dozens of matches across settings, connectors, skills, and chat composer modules, revealing widespread use of EditorState, ToolsEditor, ConnectionToolsEditor, and CodeEditor component patterns. This information helps map where editor-related types and components are defined and consumed.

## Facts
- Command: grep -rniE "external.{0,3}editor|\"editor\"|editor:" --include=*.ts --include=*.tsx --include=*.py apps/desktop/src hermes_cli tui_gateway web/src 2>/dev/null | grep -viE "vscode|codicon|monaco|editor\b.*import" | head -40
- Command executed successfully with no errors (is_error: false, status: ok)
- Duration: 3822 ms
- Found editor references in connection-editor.tsx, cloud-machines-panel.tsx, model-route-dialog.test.tsx, config-field.tsx, connections-registry.tsx
- Found editor references in tools-list.tsx, connection-tools-page.tsx, connection-tools-editor.ts, skills-tab.test.tsx
- Found editor references in multiple chat sidebar test files (profile-menu-unserved, profile-rail-fleet, profile-rail-connect, profile-rail-sandboxed, profile-rail-status)
- Found editor references in composer/directive-scope.test.ts and composer/index.tsx
- Excluded vscode, codicon, monaco, and editor import lines from results

## Concepts
- grep search
- editor references
- TypeScript
- React components

## Files
- `apps/desktop/src/app/settings/connection-editor.tsx`
- `apps/desktop/src/app/settings/cloud-machines-panel.tsx`
- `apps/desktop/src/app/settings/delegation/model-route-dialog.test.tsx`
- `apps/desktop/src/app/settings/config-field.tsx`
- `apps/desktop/src/app/settings/connections-registry.tsx`
- `apps/desktop/src/app/capabilities/connectors/tools-list.tsx`
- `apps/desktop/src/app/capabilities/connectors/redesign/connection-tools-page.tsx`
- `apps/desktop/src/app/capabilities/connectors/redesign/connection-tools-editor.ts`
- `apps/desktop/src/app/capabilities/skills/skills-tab.test.tsx`
- `apps/desktop/src/app/chat/composer/index.tsx`
- `apps/desktop/src/app/chat/composer/directive-scope.test.ts`

_Importance: 4 · Confidence: 1_
