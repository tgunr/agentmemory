---
type: FileRead
title: ClientSession.swift safety preview and confirmation logic
description: Read lines 990-1109 of the Freefall client session handling
resource: agentmemory://observation/obs_mxxgiab4_17733c77a2c7
tags: ["Swift", "FreefallClient", "ClientSession", "safety preview", "confirmation countdown", "ink drawing", "global coordinate mapping", "overlay UI", "fileread"]
timestamp: 2026-12-21T15:55:38.032031+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

Read ClientSession.swift lines 990-1109, covering safety preview gating, confirmation countdown policy, ink drawing, say output, and ink clipping. These details define how the Freefall client renders agent actions and confirmations locally.

## Facts
- preview(_ s: SafetyEvent) runs only when !takeoverPending && !stopped && config.flyToTargets, with overlay and a point from s.frame_seq frames[$0] ?? latest, then calls o.model.preview(to: p).
- previewPoint maps a SafetyEvent target through Mapping.toGlobal(t.x, t.y) and returns CGPoint; returns nil if target/mapping missing or coordinates are non-finite.
- confirmWait(requested:limit:) caps at limit when finite and > 0 (otherwise 10 s), falls back to cap for non-positive/nonsense requested, and returns min(asked, cap).
- confirm(_ r: ConfirmRequest) calls o.model.requestConfirm with id/summary/countdown when overlay exists; otherwise uses config.autoConfirm ?? false, logs "confirmation approved/denied by --confirm policy", and sends Eventtype.confirmReply with ConfirmReply(confirmID, approved).
- ink(_ i: InkDraw) reads x/y/w/h params (w defaults r*2 or 40, h defaults w), maps corners to global, draws in Theme.Palette.canopy until BuddyModel.now + (ttl_ms ?? 1200)/1000, with optional text and inkClip(m).
- say(_ text:) calls overlay?.model.say(text), speaks via speaker unless live == nil and !stopped, and logs via events.say(text).
- inkClip(_ m:) targets the target app's windows when config.targetApp != nil (the process capture is bound to), else the frame's area; returns global CGRect points.

## Concepts
- Swift
- FreefallClient
- ClientSession
- safety preview
- confirmation countdown
- ink drawing
- global coordinate mapping
- overlay UI

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/ClientSession.swift`

_Importance: 3 · Confidence: 1_
