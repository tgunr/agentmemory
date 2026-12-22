---
type: CommandRun
title: Inspected build_dmg.sh notarization config and p8 key presence
description: freefall project at /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxibb1z_ef108f8b96a3
tags: ["macOS notarization", "notarytool", "App Store Connect API key", "p8 private key", "DMG build", "commandrun"]
timestamp: 2026-12-21T16:46:11.639382+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect notarization-related lines in scripts/build_dmg.sh and verify the App Store Connect p8 private key file. The script supports two notarization auth methods: a keychain profile or API key environment variables, and submits via xcrun notarytool with a 30-minute wait timeout.

## Facts
- scripts/build_dmg.sh line 14 documents FREEFALL_NOTARY_PROFILE for notarytool keychain profile via xcrun notarytool store-credentials NAME
- Line 15 documents alternative env vars: FREEFALL_NOTARY_KEY + FREEFALL_NOTARY_KEY_ID + FREEFALL_NOTARY_ISSUER for App Store Connect API key
- Line 39 sets NOTARY_ARGS from helper script plan --field notary
- Line 45 runs xcrun notarytool submit "$1" $NOTARY_ARGS --wait --timeout 30m
- Private key file exists at ~/.appstoreconnect/private_keys/AuthKey_A67SDP4QFK.p8; content was redacted in output

## Concepts
- macOS notarization
- notarytool
- App Store Connect API key
- p8 private key
- DMG build

## Files
- `/Users/davec/Work/freefall/scripts/build_dmg.sh`
- `~/.appstoreconnect/private_keys/AuthKey_A67SDP4QFK.p8`

_Importance: 5 · Confidence: 1_
