---
type: discovery
title: Skill Discovery: macos-menubar-apps
description: Technical documentation for building macOS menu bar utilities in Python
resource: agentmemory://observation/obs_mxnn2fg7_9f2c38ff7cec
tags: ["macOS menu bar app", "rumps", "PyObjC", "AppKit thread safety", "Cocoa key-down monitor", "TCC permissions", "LSUIElement", "discovery"]
timestamp: 2026-12-14T19:01:33.751720+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 5
confidence: 1
---
# Summary

The agent retrieved the `macos-menubar-apps` skill documentation. This provides critical architectural patterns for macOS development in Python, specifically regarding thread safety, event monitoring, and permission handling for menu bar utilities.

## Facts
- Recommended stack: `rumps` + PyObjC (`pyobjc-framework-Cocoa`) + `sounddevice` + `mlx-whisper`.
- Architecture requirement: Keep the app single-threaded; AppKit is only thread-safe on the main thread.
- Avoid `rumps.Timer` for event pumping due to `weakref` issues; use `AppHelper.callAfter` if threading is unavoidable.
- Global hotkeys should use `NSEvent.addGlobalMonitorForEventsMatchingMask_handler_` instead of `pynput`.
- Audio capture requires matching the input device's sample rate (often 48 kHz) before resampling to 16 kHz for Whisper.
- To ensure TCC permissions (Microphone/Accessibility), ship as a minimal `.app` bundle with `LSUIElement=true`.

## Concepts
- macOS menu bar app
- rumps
- PyObjC
- AppKit thread safety
- Cocoa key-down monitor
- TCC permissions
- LSUIElement

_Importance: 5 · Confidence: 1_
