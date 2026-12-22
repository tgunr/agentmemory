---
type: CommandRun
title: App Store Connect credential discovery
description: Terminal command inspected ASC private keys, itmstransporter config, and keychain notary profiles
resource: agentmemory://observation/obs_mxxiab6j_b70740cf8e55
tags: ["App Store Connect API key", "code signing credentials", "itmstransporter", "altool", "commandrun"]
timestamp: 2026-12-21T16:45:25.147287+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A terminal command probed Apple Store Connect authentication configuration on the user's machine. It discovered an App Store Connect API private key (AuthKey_A67SDP4QFK.p8) but no itmstransporter configuration or stored keychain notary profiles, indicating partial deployment credential setup.

## Facts
- Command found /Users/davec/.appstoreconnect/private_keys/AuthKey_A67SDP4QFK.p8 (257 bytes)
- No ~/.itmstransporter directory or config exists
- No stored notary profiles in keychain for com.apple.gke.notary.tool
- Command exit code was 0 with no error

## Concepts
- App Store Connect API key
- code signing credentials
- itmstransporter
- altool

## Files
- `/Users/davec/.appstoreconnect/private_keys/AuthKey_A67SDP4QFK.p8`

_Importance: 5 · Confidence: 1_
