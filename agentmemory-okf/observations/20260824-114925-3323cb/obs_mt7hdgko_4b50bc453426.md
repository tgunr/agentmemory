---
type: CommandRun
title: Probe cua-driver permissions and help
description: Testing macOS ScreenCaptureKit permissions and driver capabilities
resource: agentmemory://observation/obs_mt7hdgko_4b50bc453426
tags: ["macOS ScreenCaptureKit", "TCC (Transparency, Consent, and Control)", "computer-use automation", "permissions grant", "commandrun"]
timestamp: 2026-08-24T16:59:02.565884+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 6
confidence: 1
---
# Summary

The command probed the current permission state of cua-driver and inspected its help documentation. While basic accessibility is granted, the driver cannot currently perform direct screen capture due to a lack of ScreenCaptureKit consent, which requires specific macOS privacy settings adjustments.

## Facts
- Screen Recording and Accessibility permissions are currently granted.
- Direct ScreenCaptureKit capture (private-window-picker bypass) is failing or denied.
- The driver identity is com.trycua.driver.
- Suggested fix for stale permissions: tccutil reset ScreenCapture com.trycua.driver.
- cua-driver version is 0.21.0.

## Concepts
- macOS ScreenCaptureKit
- TCC (Transparency, Consent, and Control)
- computer-use automation
- permissions grant

## Files
- `/Users/davec/.local/bin/cua-driver`

_Importance: 6 · Confidence: 1_
