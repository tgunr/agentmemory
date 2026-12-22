---
type: file_edit
title: Patch statusbar imports caused syntax error
description: Edited use-statusbar-items.tsx in the desktop app; LSP reports import and symbol errors
resource: agentmemory://observation/obs_muo7zofe_7b0e827f56e6
tags: ["TypeScript imports", "LSP diagnostics", "desktop status bar hook", "import formatting", "file_edit"]
timestamp: 2026-09-30T14:48:10.343479+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 6
confidence: 1
---
# Summary

A patch to the desktop statusbar hook collapsed two import statements into one line, creating a TypeScript syntax error at line 36. Additional diagnostics also report a missing SessionContextRail symbol and a missing toggleSessionContext property. The edit should be corrected by restoring the newline separation and resolving the reported symbol/type issues.

## Facts
- Modified file: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- The patch removed the newline after the ApprovalModeRequester import and merged the file-actions import onto the same line.
- The resulting merged line is: import type { ApprovalModeRequester } from '@/store/approval-mode'import { copyFilePath, revealFile, shouldOfferLocalReveal } from '@/store/file-actions'
- LSP diagnostic: ERROR [36:67] ';' expected. [1005] (typescript)
- LSP diagnostic: ERROR [493:24] Cannot find name 'SessionContextRail'. [2304] (typescript)
- LSP diagnostic: ERROR [494:27] Property 'toggleSessionContext' does not exist on the current statusbar context type. [2551] (typescript)
- Linter was skipped because no linter is configured for .tsx files.

## Concepts
- TypeScript imports
- LSP diagnostics
- desktop status bar hook
- import formatting

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 6 · Confidence: 1_
