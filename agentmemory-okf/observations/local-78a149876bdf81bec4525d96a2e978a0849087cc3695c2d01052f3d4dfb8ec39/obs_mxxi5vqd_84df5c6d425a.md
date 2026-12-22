---
type: CommandRun
title: Checked App Store Connect keys and notarytool profiles
description: Terminal command in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxi5vqd_84df5c6d425a
tags: ["App Store Connect API key", "notarytool", "macOS keychain", "code signing notarization", "commandrun"]
timestamp: 2026-12-21T16:41:58.501961+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A terminal command inspected App Store Connect private keys and stored notarytool credentials. It discovered one API key file (AuthKey_A67SDP4QFK.p8) but no saved notarytool profile in the keychain, indicating notarization may require manual API key configuration.

## Facts
- Found private key AuthKey_A67SDP4QFK.p8 in ~/.appstoreconnect/private_keys/
- No notarytool profiles found in macOS keychain for com.apple.gke.notary.tool
- Command exit code 0, duration 1027 ms, no error

## Concepts
- App Store Connect API key
- notarytool
- macOS keychain
- code signing notarization

## Files
- `~/.appstoreconnect/private_keys/AuthKey_A67SDP4QFK.p8`

_Importance: 5 · Confidence: 1_
