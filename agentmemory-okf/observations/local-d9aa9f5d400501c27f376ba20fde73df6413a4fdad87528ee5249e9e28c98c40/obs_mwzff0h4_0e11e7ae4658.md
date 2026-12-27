---
type: file_edit
title: Patched macOS integrations reference with TCC permission guidance
description: references/finder-automation.md — macos-integrations section updated via skill_manage
resource: agentmemory://observation/obs_mwzff0h4_0e11e7ae4658
tags: ["TCC permissions", "macOS app bundle code signing", "osascript Automation bypass", "SFSpeechRecognizer on-device recognition", "Launch Services lsregister", "file_edit"]
timestamp: 2026-11-27T20:20:55.720437+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 6
confidence: 1
---
# Summary

A patch was applied to references/finder-automation.md updating the macos-integrations section. The edit removed reliance on NSAppleScript inside the Swift tool for Finder automation, replacing it with osascript shell-out to avoid TCC Automation permission prompts. It also added comprehensive guidance on macOS TCC permissions for microphone/speech recognition, app bundle wrapping, code signing entitlements, Launch Services registration, and BTT trigger invocation via open -W.

## Facts
- Replaced NSAppleScript-based Finder selection with Process() shelling out to /usr/bin/osascript to bypass Automation TCC issues inside app bundles
- Added detailed TCC permissions path: wrap binary in .app bundle with NSMicrophoneUsageDescription and NSSpeechRecognitionUsageDescription in Info.plist, LSUIElement=true, ad-hoc code sign with com.apple.security.device.audio-input entitlement, register with lsregister
- BTT trigger should use open -W "$HOME/Applications/MyApp.app" instead of bare binary path for TCC eligibility
- Notifications via display notification also have Automation TCC problems in app bundles — shell out to osascript for those too
- Emphasized always logging speech recognition results (transcripts, errors, auth status) to a file because the tool runs backgrounded from BTT with no visible stdout/stderr

## Concepts
- TCC permissions
- macOS app bundle code signing
- osascript Automation bypass
- SFSpeechRecognizer on-device recognition
- Launch Services lsregister

## Files
- `references/finder-automation.md`

_Importance: 6 · Confidence: 1_
