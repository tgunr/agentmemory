---
type: CommandRun
title: Run cua-driver diagnose
description: Checking TCC permissions and installation status
resource: agentmemory://observation/obs_mt7hdb3s_a5a3f3ecd500
tags: ["TCC (Transparency, Consent, and Control)", "macOS Accessibility permissions", "ScreenCaptureKit", "driver diagnostics", "commandrun"]
timestamp: 2026-08-24T16:58:55.478108+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 4
confidence: 1
---
# Summary

The user ran a diagnostic command on the cua-driver to check system permissions and installation integrity. The driver has accessibility and screen recording permissions, but direct capture permissions have not been explicitly verified.

## Facts
- cua-driver version: 0.21.0
- Accessibility (AXIsProcessTrusted): true
- Screen recording (CGPreflightScreenCaptureAccess): true
- Direct capture probe: not_checked (requires manual grant)
- Bundle exists at /Applications/CuaDriver.app
- Symlink exists at /Users/davec/.local/bin/cua-driver
- TCC database read failed due to permission restrictions

## Concepts
- TCC (Transparency, Consent, and Control)
- macOS Accessibility permissions
- ScreenCaptureKit
- driver diagnostics

## Files
- `/Applications/CuaDriver.app`
- `/Users/davec/.local/bin/cua-driver`
- `/Users/davec/.cua-driver`

_Importance: 4 · Confidence: 1_
