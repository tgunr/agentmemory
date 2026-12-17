---
type: FileRead
title: Read Tooltip Component
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/components/ui/tooltip.tsx
resource: agentmemory://observation/obs_muo7tu5k_a846a2ab6d5b
tags: ["Radix UI", "React Context", "Input Modality", "Focus Management", "Accessibility (a11y)", "fileread"]
timestamp: 2026-09-30T14:43:37.827363+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

The file contains the implementation of the Tooltip UI component. It includes specialized logic to handle focus-driven tooltip triggers, specifically designed to prevent tooltips from popping up when focus is restored to a button after a mouse interaction (like selecting from a menu).

## Facts
- Uses Radix UI Tooltip primitive.
- Implements TIP_DELAY_MS (200ms) and TIP_SKIP_DELAY_MS (300ms) for hover behavior.
- Uses a custom `suppressNonKeyboardFocusOpen` function to prevent tooltips from reopening on mouse-based focus restoration.
- Integrates with `lastInputModality` to distinguish between keyboard and pointer interaction.
- Includes a `TooltipAnchor` context for managing anchor refs.

## Concepts
- Radix UI
- React Context
- Input Modality
- Focus Management
- Accessibility (a11y)

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/ui/tooltip.tsx`

_Importance: 3 · Confidence: 1_
