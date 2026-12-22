---
type: file_write
title: Wrote freefall-notarize.sh script for Developer ID notarization
description: Bash script to notarize and staple Freefall app for Gatekeeper acceptance
resource: agentmemory://observation/obs_mxxih2wa_04f95f36dc4f
tags: ["macOS notarization", "Developer ID signing", "Gatekeeper", "App Store Connect API", "notarytool", "stapler", "file_write"]
timestamp: 2026-12-21T16:50:41.002672+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A bash script was written to automate macOS Developer ID notarization for the Freefall application. The script verifies the app's Developer ID signature, submits the zipped app to Apple's notarytool service using an App Store Connect API key, staples the resulting notarization ticket, and validates Gatekeeper acceptance via spctl. This ensures the app can run on other Macs without Gatekeeper blocking it.

## Facts
- File written to /Users/davec/usr/bin/freefall-notarize.sh (2197 bytes)
- Input path was /Users/davec/bin/freefall-notarize.sh
- Script verifies Developer ID signature with codesign before submission
- Uses xcrun notarytool submit with App Store Connect API key (key, key-id, issuer)
- Staples notarization ticket with xcrun stapler staple and validates with spctl
- Default API key: ~/.appstoreconnect/private_keys/AuthKey_A67SDP4QFK.p8, key ID: A67SDP4QFK
- Requires FREEFALL_NOTARY_ISSUER env var (App Store Connect API key Issuer UUID)
- Write operation completed successfully in 16810ms with no errors

## Concepts
- macOS notarization
- Developer ID signing
- Gatekeeper
- App Store Connect API
- notarytool
- stapler

## Files
- `/Users/davec/usr/bin/freefall-notarize.sh`

_Importance: 5 · Confidence: 1_
