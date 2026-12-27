---
type: FileRead
title: Read use-statusbar-items.tsx lines 700-773
description: Trailing statusbar item definitions in the desktop shell hook
resource: agentmemory://observation/obs_mxixes7f_b1e8d3fd6cfb
tags: ["React hooks", "statusbar items", "fileread"]
timestamp: 2026-12-11T11:52:15.435098+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 2
confidence: 1
---
# Summary

This read captured the later portion of the statusbar item configuration hook. It shows how backend, free-tier sign-in, workspace, and project selector items are assembled, including their visibility, labels, icons, and selection handlers.

## Facts
- Read /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx with offset 700 and limit 85.
- Lines 700-728 define a backend menu item and a free-tier action item, including sign-in badge, visibility based on freeTierSignInOpen, and openFreeTierSignIn.
- Lines 729-773 define workspaceItem and a projects menu item with project tree entries, all-projects option, project selection via enterProject, and visibility based on sessionsShowing and projectTree length.
- The returned content is truncated after line 773.

## Concepts
- React hooks
- statusbar items

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 2 · Confidence: 1_
