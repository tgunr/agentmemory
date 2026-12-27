---
type: file_edit
title: Removed icon-only ConnectionSwitcher from chat sidebar
description: Edited sidebar/index.tsx to use a non-icon ConnectionSwitcher in a padded container.
resource: agentmemory://observation/obs_mtd9esth_b470a4893752
tags: ["React JSX", "Tailwind CSS", "ConnectionSwitcher", "gateway navigation", "file_edit"]
timestamp: 2026-08-28T18:02:45.218422+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

The chat sidebar connection switcher was changed from an icon-only centered control to a non-icon padded control. This updates the gateway selector UI layout while preserving navigation behavior after connection selection.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx successfully.
- Removed the iconOnly prop from the ConnectionSwitcher component.
- Changed the wrapper from flex justify-center ... py-0.5 to rounded-md ... px-1 py-0.5, removing horizontal centering.
- Kept the onConnect callback that navigates to /connections/${gatewayId} when gatewayId is truthy.
- Lint was skipped because no linter is configured for .tsx files.

## Concepts
- React JSX
- Tailwind CSS
- ConnectionSwitcher
- gateway navigation

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 4 · Confidence: 1_
