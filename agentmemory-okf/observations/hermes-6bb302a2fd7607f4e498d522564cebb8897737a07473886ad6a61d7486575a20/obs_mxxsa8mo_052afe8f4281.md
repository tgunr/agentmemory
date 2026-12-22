---
type: conversation
title: macOS 27 merged privacy panes into Device Control and Data Access
description: Freefall Accessibility grant is stale due to code signing mismatch
resource: agentmemory://observation/obs_mxxsa8mo_052afe8f4281
tags: ["macOS TCC privacy permissions", "Device Control and Data Access", "code signing requirement mismatch", "AXIsProcessTrusted", "tccutil reset", "conversation"]
timestamp: 2026-12-21T21:25:18Z
source: agentmemory
session_id: hermes-6bb302a2fd7607f4e498d522564cebb8897737a07473886ad6a61d7486575a20
importance: 5
confidence: 1
---
# Summary

User couldn't find the Accessibility app list on macOS 27 because Apple merged all per-permission app lists into Device Control and Data Access. The real issue is that Freefall's Accessibility grant is stale: the toggle appears on but tccd rejects the code requirement because the current binary is Developer ID signed while the grant was recorded against an earlier local build. This also affects Microphone and Full Disk Access grants. The fix requires toggling the permission, relaunching Freefall, and potentially resetting via tccutil.

## Facts
- macOS 27.0 (26A428) merged Accessibility, Input Monitoring, Screen Recording, and Automation into one pane called Device Control and Data Access
- The sidebar "Accessibility" row is for accessibility features (VoiceOver, Zoom, Hover Text), not app permissions
- Freefall bundle ID is ai.freefall.app; binary signed Developer ID Application: David Carlton (BG856GB4D8)
- tccd reports failed code requirement match for kTCCServiceAccessibility; stored grant was against an earlier differently-signed local build
- AXIsProcessTrusted() returns false; Capture.swift holds every frame until trust is established
- Same staleness affects Microphone grant (4 mismatches) and Full Disk Access (1)
- AXIsProcessTrusted() is polled, not live-updated, so Freefall must be relaunched after toggling
- Fix: toggle Freefall off then on in Device Control and Data Access, quit and relaunch; if switch snaps back, run tccutil reset Accessibility ai.freefall.app and re-prompt
- Media reference: /Users/davec/.hermes/profiles/develop/cache/scratch/freefall_pane.png

## Concepts
- macOS TCC privacy permissions
- Device Control and Data Access
- code signing requirement mismatch
- AXIsProcessTrusted
- tccutil reset

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/freefall_pane.png`

_Importance: 5 · Confidence: 1_
