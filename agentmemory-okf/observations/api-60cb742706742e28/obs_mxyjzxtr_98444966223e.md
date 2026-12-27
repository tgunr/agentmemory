---
type: discovery
title: Health check and PopClip extension scan across mini.local and pro.local
description: SSH diagnostics as davec on two macOS hosts via 10.1.2.1:8642
resource: agentmemory://observation/obs_mxyjzxtr_98444966223e
tags: ["SSH health check", "PopClip extension", "HTTP endpoint health", "macOS app deployment", "discovery"]
timestamp: 2026-12-22T10:21:06.687223+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 4
confidence: 1
---
# Summary

A diagnostic SSH loop compared two machines for a local HTTP health endpoint on port 8642 and the presence of a PopClip Hermes extension. mini.local is healthy with the extension installed and PopClip running, while pro.local has neither the reachable endpoint nor the extension, suggesting it needs setup/deployment.

## Facts
- mini.local: http://10.1.2.1:8642/health returned HTTP 200
- mini.local: PopClip Hermes extension present at /Users/davec/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext
- mini.local: PopClip app running with PIDs 21560 (PopClip.app) and 29164 (PopClipEventMonitorSetapp com.pilotmoon.popclip-monitor-port)
- pro.local: health endpoint unreachable, curl returned code 000
- pro.local: no matching PopClip Hermes extension directory found (zsh glob no matches)

## Concepts
- SSH health check
- PopClip extension
- HTTP endpoint health
- macOS app deployment

## Files
- `/Users/davec/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext`

_Importance: 4 · Confidence: 1_
