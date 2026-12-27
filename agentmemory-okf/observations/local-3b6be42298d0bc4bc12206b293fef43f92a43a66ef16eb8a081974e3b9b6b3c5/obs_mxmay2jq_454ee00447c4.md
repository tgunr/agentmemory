---
type: CommandRun
title: Codesign inspection and verification of Hermes.app
description: Verified macOS code signature, entitlements, and cold error markers
resource: agentmemory://observation/obs_mxmay2jq_454ee00447c4
tags: ["codesigning", "macOS entitlements", "app bundle verification", "Electron app signing", "commandrun"]
timestamp: 2026-12-13T20:34:28.838899+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Ran codesign inspection and verification on Hermes.app. The app uses an adhoc signature with no team identifier, passed deep strict verification, and has broad entitlements including JIT and library validation bypasses. A PassiveColdError marker remains present in the app bundle after signing.

## Facts
- App path: /Applications/Hermes.app
- Identifier: com.nousresearch.hermes; Signature: adhoc; TeamIdentifier: not set
- Deep strict verification passed: VERIFY OK
- Entitlements include allow-jit, disable-library-validation, audio-input, camera, calendars, reminders, apple-events, allow-unsigned-executable-memory
- PassiveColdError cold marker still present after signing (grep count: 1)
- Command completed in 409ms with exit code 0

## Concepts
- codesigning
- macOS entitlements
- app bundle verification
- Electron app signing

## Files
- `/Applications/Hermes.app`

_Importance: 5 · Confidence: 1_
