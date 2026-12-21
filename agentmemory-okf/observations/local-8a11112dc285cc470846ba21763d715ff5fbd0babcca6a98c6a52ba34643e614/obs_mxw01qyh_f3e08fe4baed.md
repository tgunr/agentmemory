---
type: CommandRun
title: Read first 120 lines of workspace-controls.tsx
description: Terminal sed command on composer workspace controls component
resource: agentmemory://observation/obs_mxw01qyh_f3e08fe4baed
tags: ["React component", "TypeScript", "nanostores state management", "composer UI", "project picker", "approval mode selector", "desktop application", "commandrun"]
timestamp: 2026-12-20T15:27:06.425110+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 4
confidence: 1
---
# Summary

A terminal command read the first 120 lines of workspace-controls.tsx, revealing a React TypeScript component that renders project/working directory picker and approval mode selector pills in the composer top row. The component uses nanostores for state management and integrates with session view, project tree, approval modes, and desktop filesystem utilities.

## Facts
- File path: ~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/workspace-controls.tsx
- Command: cd ~/.hermes/hermes-agent/apps/desktop/src; sed -n 1,120p app/chat/composer/workspace-controls.tsx
- Command completed successfully with status ok and duration_ms 92
- File defines ComposerWorkspaceControls and ComposerProjectPill React components
- Component props interface: ComposerWorkspaceControlsProps with busy, cwd, disabled, onChangeCwd, profile, sessionId
- Imports include nanostores/react, React hooks, @/app/chat/session-view, @/app/shell/approval-owner, @/components/ui/button, dropdown-menu components, @/i18n, @/lib/desktop-fs, @/lib/display-path, @/lib/icons, @/lib/path-compare, @/lib/utils, @/store/approval-mode, @/store/file-actions, @/store/layout, @/store/profile, @/store/projects, @/store/session
- Component renders ComposerProjectPill and ComposerApprovalPill in a flex row with data-slot="composer-workspace-controls"

## Concepts
- React component
- TypeScript
- nanostores state management
- composer UI
- project picker
- approval mode selector
- desktop application

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/workspace-controls.tsx`

_Importance: 4 · Confidence: 1_
