---
type: file_edit
title: Added iconOnly prop to ConnectionSwitcherTrigger
description: Desktop chat sidebar connection switcher component update
resource: agentmemory://observation/obs_mtd5k5gu_13b0f973d159
tags: ["React TSX component props", "ConnectionSwitcherTrigger iconOnly prop", "desktop chat sidebar UI", "file_edit"]
timestamp: 2026-08-28T16:14:56.427215+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

A patch added iconOnly support to the connection switcher trigger in the desktop chat sidebar. This likely aligns the trigger rendering with compact or icon-only layouts. The edit succeeded and the diff confirms the single added prop.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Added iconOnly={iconOnly} to the ConnectionSwitcherTrigger component invocation
- The new prop was inserted after compact and before pending in the JSX attributes
- Patch tool reported success with a one-line diff; lint was skipped because no linter exists for .tsx files

## Concepts
- React TSX component props
- ConnectionSwitcherTrigger iconOnly prop
- desktop chat sidebar UI

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 4 · Confidence: 1_
