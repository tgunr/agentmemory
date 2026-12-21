---
type: CommandRun
title: macOS code signing and bundle verification for Hermes.app
description: Release mac-arm64 build diagnostics
resource: agentmemory://observation/obs_muuvoxb9_76ff39b1b83d
tags: ["macOS code signing", "spctl Gatekeeper assessment", "Info.plist bundle version", "Hermes desktop app", "commandrun"]
timestamp: 2026-10-05T06:38:16.483449+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

Ran code signing, spctl, Info.plist, and ~/jo directory checks on Hermes.app for the mac-arm64 release. codesign verification passed but spctl rejected the app, indicating a notarization or Gatekeeper issue. Bundle version is 0.0.0 and no Hermes process was found actively using ~/jo.

## Facts
- codesign --verify --deep --strict Hermes.app exit=0
- spctl -a -vvv Hermes.app: rejected
- Info.plist CFBundleVersion = 0.0.0
- Info.plist CFBundleExecutable = Hermes
- ~/jo/installs contains one install directory: 977a2b64e85cdb79
- ~/jo/runtime contains active_sessions.json and active_sessions.lock
- ~/jo/runtimes contains llamacpp
- No Hermes process found using ~/jo

## Concepts
- macOS code signing
- spctl Gatekeeper assessment
- Info.plist bundle version
- Hermes desktop app

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Users/davec/jo/installs`
- `/Users/davec/jo/runtime`
- `/Users/davec/jo/runtimes`

_Importance: 4 · Confidence: 1_
