---
type: CommandRun
title: Verified code signing of Freefall.app bundles
description: Compared installed vs built app signatures using codesign
resource: agentmemory://observation/obs_mxvzowgp_d632feabe13c
tags: ["macOS code signing", "codesign adhoc vs certificate signature", "app bundle Gatekeeper verification", "commandrun"]
timestamp: 2026-12-20T15:17:07.033268+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Ran codesign to inspect and compare code signing on two Freefall.app bundles: the installed copy in /Applications (adhoc/runtime signature, no team ID) and the locally built copy (proper certificate signature with a specific leaf hash). This matters because it reveals the installed app uses an adhoc signature while the build output uses a real certificate, which could affect Gatekeeper behavior or entitlements.

## Facts
- Command: codesign -dv --verbose=2 /Applications/Freefall.app and codesign -d -r- --verbose=2 for both installed and built bundles
- /Applications/Freefall.app is adhoc signed (runtime), no TeamIdentifier, arm64 Mach-O thin, Runtime Version 26.5.0, designated => cdhash H"4b3c0714c291133bbd9dcf9333034a11d4b80e03"
- /Users/davec/Work/freefall/app/build/Freefall.app is certificate signed with leaf H"343e353f3032d30b9eab3fcd7dc69985253b88fe", designated requirement uses identifier "ai.freefall.app"
- Both bundles have identifier ai.freefall.app, 1 total signature, exit code 0

## Concepts
- macOS code signing
- codesign adhoc vs certificate signature
- app bundle Gatekeeper verification

## Files
- `/Applications/Freefall.app`
- `/Users/davec/Work/freefall/app/build/Freefall.app`

_Importance: 5 · Confidence: 1_
