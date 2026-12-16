---
type: file_edit
title: Update debugging documentation and add mic signal probe
description: Enhancing troubleshooting for audio silence and CoreAudio stalls
resource: agentmemory://observation/obs_mxosgm5s_e8a23f73aeae
tags: ["CoreAudio HAL stall", "Digital silence vs recognizer error", "AVFoundation audio input", "TCC permissions", "macOS audio debugging", "file_edit"]
timestamp: 2026-12-15T14:20:19.888897+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 6
confidence: 1
---
# Summary

The developer updated the automation documentation and added a Swift-based diagnostic tool to help troubleshoot audio input issues. This helps distinguish between speech recognition errors, TCC permission issues, and digital silence/CoreAudio hardware stalls.

## Facts
- Empty transcripts with task.state=0 often indicate digital silence rather than recognizer failure.
- Added `scripts/mic_signal_probe.swift` to measure peak amplitude and differentiate silence from recognizer issues.
- Identified CoreAudio HAL stalls (e.g., `AVAudioIOUnit_OSX::BindToDeviceInternal`) as a cause for hangs during audio engine startup.
- Provided instructions for using `SwitchAudioSource` and `system_profiler` to debug per-device audio input.

## Concepts
- CoreAudio HAL stall
- Digital silence vs recognizer error
- AVFoundation audio input
- TCC permissions
- macOS audio debugging

## Files
- `references/finder-automation.md`
- `scripts/mic_signal_probe.swift`

_Importance: 6 · Confidence: 1_
