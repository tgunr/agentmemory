---
type: Search
title: Search App.tsx for status and gateway indicator references
description: grep of web/src/App.tsx looking for statusStack, pulse, waveform, and gateway terms
resource: agentmemory://observation/obs_ms7cekcq_42157d4cc241
tags: ["status indicator component", "gateway status", "SidebarStatusStrip", "animate-pulse", "search"]
timestamp: 2026-07-30T10:00:13.702442+00:00
source: agentmemory
session_id: 20260730_044312_76bb72
importance: 2
confidence: 1
---
# Summary

A grep was run to locate status-stack or gateway indicator logic in the web app's App.tsx. The results show that status rendering is centralized in SidebarStatusStrip and gatewayLine, and that an animate-pulse class is used for active actions. This matters for understanding how gateway and session status are surfaced in the UI.

## Facts
- Line 66 imports SidebarStatusStrip and gatewayLine from "@/components/SidebarStatusStrip".
- Lines 970 and 975 describe running "hermes update" and restarting the gateway when it finishes.
- Line 1073 states that restarting the Hermes gateway causes connected channels and active sessions to reconnect afterward.
- Line 1156 applies the "animate-pulse" class when isActionRunning is true and spin is false.
- Lines 1247-1251 set the label from t.status.gateway and gatewayLine(status, t), producing a label of the form `${t.status.gateway} ${gw.label}`.

## Concepts
- status indicator component
- gateway status
- SidebarStatusStrip
- animate-pulse

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/App.tsx`

_Importance: 2 · Confidence: 1_
