---
type: Search
title: StatusRule component locations in appChrome.tsx
description: grep results showing StatusRule imports, usage, definition, and interface
resource: agentmemory://observation/obs_mu9ibv91_0794aaea7c13
tags: ["StatusRule component", "overlay store", "TUI component architecture", "search"]
timestamp: 2026-09-20T07:41:02.577497+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

A grep search located the StatusRule component and its associated occluded state store within appChrome.tsx. The component imports $isStatusRuleOccluded from overlayStore.js, uses it in multiple places, and defines both the exported StatusRule function (lines 487-512) and StatusRuleProps interface (line 936). This establishes where status bar rule rendering and occlusion logic live in the TUI.

## Facts
- File: ~/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx
- Line 10: import { $isStatusRuleOccluded } from '../app/overlayStore.js'
- Lines 137, 399, 422: useStore($isStatusRuleOccluded) calls
- Line 155: comment explaining $isStatusRuleOccluded vs $isBlocked
- Lines 487-512: export function StatusRule definition
- Line 936: interface StatusRuleProps definition

## Concepts
- StatusRule component
- overlay store
- TUI component architecture

## Files
- `~/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 4 · Confidence: 1_
