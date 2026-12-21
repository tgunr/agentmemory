---
type: CommandRun
title: Inspected macOS code signature and entitlements of Hermes.app
description: Ran codesign -dv on /Applications/Hermes.app to check signing identity and entitlements
resource: agentmemory://observation/obs_mxm9p63b_4796033eccb9
tags: ["macOS code signing", "app entitlements", "ad-hoc signature", "Hermes app", "com.nousresearch.hermes", "commandrun"]
timestamp: 2026-12-13T19:59:33.911586+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Ran codesign to inspect the Hermes.app bundle on macOS. The app is signed ad-hoc with no team identifier, runs under runtime version 26.5.0, and has broad entitlements including JIT, unsigned executable memory, library validation disabled, and access to audio input, camera, calendars, and reminders. This reveals the app's security profile and capabilities.

## Facts
- Tool: terminal, command: codesign -dv --entitlements :- /Applications/Hermes.app plus codesign -dv /Applications/Hermes.app
- Exit code 0, no error, duration 283 ms
- Executable: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Bundle identifier: com.nousresearch.hermes
- Format: app bundle with Mach-O thin (arm64), CodeDirectory v=20500
- Signature: adhoc, TeamIdentifier not set, Runtime Version 26.5.0
- Entitlements include: apple-events, allow-jit, allow-unsigned-executable-memory, disable-library-validation, audio-input, camera, calendars, reminders
- Sealed Resources version 2, 13 rules, 714 files; Internal requirements count 1

## Concepts
- macOS code signing
- app entitlements
- ad-hoc signature
- Hermes app
- com.nousresearch.hermes

## Files
- `/Applications/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 5 · Confidence: 1_
