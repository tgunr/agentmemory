---
type: FileRead
title: Read SlashPopover.tsx
description: Slash-command autocomplete popover component
resource: agentmemory://observation/obs_mtf7ykkh_88901874b70f
tags: ["React forwardRef", "slash command autocomplete", "debounced fetch", "keyboard navigation", "fileread"]
timestamp: 2026-08-30T02:57:40.766836+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

Read the SlashPopover component, which provides debounced slash-command autocomplete above the chat composer. It fetches completions through the gateway, tracks the selected item and replacement range, and exposes keyboard handling to the parent composer.

## Facts
- File path is /Users/davec/.hermes/hermes-agent/web/src/components/SlashPopover.tsx
- Exports CompletionItem, SlashPopoverHandle, and the SlashPopover forwardRef component
- Props are input, gw (GatewayClient or null), and onApply(nextInput)
- State includes items, selected, replaceFrom, and lastInputRef
- Completion fetch is debounced by 60ms and calls gw.request("complete.slash", { text: trimmed })
- Fetch only runs when input starts with "/" and differs from lastInputRef.current
- apply builds the next input as input.slice(0, replaceFrom) + item.text
- visible is true only when items.length is greater than 0 and input starts with "/"
- handleKey consumes ArrowDown, ArrowUp, and Tab when visible

## Concepts
- React forwardRef
- slash command autocomplete
- debounced fetch
- keyboard navigation

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/components/SlashPopover.tsx`

_Importance: 3 · Confidence: 1_
