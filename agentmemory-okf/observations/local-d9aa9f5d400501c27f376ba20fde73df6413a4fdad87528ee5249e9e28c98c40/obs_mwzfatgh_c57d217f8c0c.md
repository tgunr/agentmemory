---
type: CommandRun
title: Code signed app with audio-input entitlement
description: Terminal command executed successfully (exit code 0)
resource: agentmemory://observation/obs_mwzfatgh_c57d217f8c0c
tags: ["macOS code signing", "entitlements plist", "com.apple.security.device.audio-input", "TCC permissions", "commandrun"]
timestamp: 2026-11-27T20:17:40.001679+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

Signed the Categorize Panel Voice app with an ad-hoc signature and a custom entitlements plist requesting microphone/audio-input permission. The codesign succeeded and verification confirmed the entitlement is embedded, likely to bypass TCC.db permission prompts for audio input.

## Facts
- Created /tmp/categorize-panel/entitlements.plist with com.apple.security.device.audio-input set to true
- Ran codesign -s - --force --deep --entitlements on /Users/davec/Applications/Categorize Panel Voice.app
- codesign output: replacing existing signature; verified entitlement com.apple.security.device.audio-input = true
- Task ID: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40

## Concepts
- macOS code signing
- entitlements plist
- com.apple.security.device.audio-input
- TCC permissions

## Files
- `/tmp/categorize-panel/entitlements.plist`
- `/Users/davec/Applications/Categorize Panel Voice.app`

_Importance: 5 · Confidence: 1_
