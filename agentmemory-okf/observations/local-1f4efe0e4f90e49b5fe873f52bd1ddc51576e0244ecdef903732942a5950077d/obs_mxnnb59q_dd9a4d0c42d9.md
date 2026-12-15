---
type: discovery
title: Skill Discovery: macOS Menubar Apps in Python
description: Technical guide for building macOS utilities using rumps and PyObjC
resource: agentmemory://observation/obs_mxnnb59q_dd9a4d0c42d9
tags: ["macOS menu bar app", "rumps", "PyObjC", "AppKit threading", "Cocoa key-down monitor", "TCC permissions", "LSUIElement", "discovery"]
timestamp: 2026-12-14T19:08:20.462590+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 7
confidence: 1
---
# Summary

The agent retrieved a specialized skill guide for developing macOS menu bar applications in Python. This provides critical architectural constraints regarding threading, event monitoring, and permission handling (TCC) for future macOS-related tasks.

## Facts
- Recommended stack: `rumps` (NSStatusItem wrapper), PyObjC (`pyobjc-framework-Cocoa`), `sounddevice`, and `mlx-whisper`.
- Architecture requirement: Keep AppKit operations on the main thread; use `AppHelper.callAfter` if threads are unavoidable.
- Avoid `rumps.Timer` for event pumping due to unreliable behavior with `weakref.WeakKeyDictionary`.
- Global hotkeys should use `NSEvent.addGlobalMonitorForEventsMatchingMask_handler_` instead of `pynput` to avoid listener thread overhead.
- Audio capture requires matching the device's native samplerate (often 48 kHz) before resampling to 16 kHz for Whisper.
- TCC permissions (Microphone, Accessibility) are required; an all-zero audio buffer indicates TCC is withholding access.
- Applications should be packaged as `.app` bundles with `LSUIElement=true` in `Info.plist` to appear in the menu bar.

## Concepts
- macOS menu bar app
- rumps
- PyObjC
- AppKit threading
- Cocoa key-down monitor
- TCC permissions
- LSUIElement

## Files
- `~/Applications/<Name>.app/Contents/Info.plist`

_Importance: 7 · Confidence: 1_
