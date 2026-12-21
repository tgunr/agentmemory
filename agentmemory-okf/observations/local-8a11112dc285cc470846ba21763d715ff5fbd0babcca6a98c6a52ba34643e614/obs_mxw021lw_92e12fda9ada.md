---
type: CommandRun
title: Grep search for ComposerWorkspaceControls and ComposerProjectPill references
description: Searched .tsx files under desktop/src for usages excluding test files and the source file itself
resource: agentmemory://observation/obs_mxw021lw_92e12fda9ada
tags: ["React component imports", "Component dependency mapping", "commandrun"]
timestamp: 2026-12-20T15:27:20.228121+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 4
confidence: 1
---
# Summary

A terminal grep command was executed to locate all usages of ComposerWorkspaceControls and ComposerProjectPill across TypeScript React files in the desktop app source, excluding test files and workspace-controls.tsx itself. The search found four references across compact-controls-sheet.tsx and controls.tsx, both importing from ./workspace-controls. This identifies which consumer components depend on the workspace-controls module for potential refactoring or modification.

## Facts
- Command exited with code 0 and returned matches in 2 files
- ./app/chat/composer/compact-controls-sheet.tsx line 37 imports ComposerApprovalPill, ComposerProjectPill, useComposerApprovalMode from './workspace-controls'
- ./app/chat/composer/compact-controls-sheet.tsx line 620 renders <ComposerProjectPill>
- ./app/chat/composer/controls.tsx line 35 imports ComposerWorkspaceControls from './workspace-controls'
- ./app/chat/composer/controls.tsx line 340 renders <ComposerWorkspaceControls>

## Concepts
- React component imports
- Component dependency mapping

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/compact-controls-sheet.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/controls.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/workspace-controls.tsx`

_Importance: 4 · Confidence: 1_
