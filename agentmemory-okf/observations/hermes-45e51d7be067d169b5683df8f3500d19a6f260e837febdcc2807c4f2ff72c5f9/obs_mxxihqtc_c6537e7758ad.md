---
type: conversation
title: Freefall.app installed and notarization helper prepared
description: Developer ID build deployed to /Applications, awaiting notarization API key
resource: agentmemory://observation/obs_mxxihqtc_c6537e7758ad
tags: ["macOS app notarization", "Developer ID signing", "Gatekeeper", "spctl", "LaunchServices", "App Store Connect API", "conversation"]
timestamp: 2026-12-21T16:51:12Z
source: agentmemory
session_id: hermes-45e51d7be067d169b5683df8f3500d19a6f260e837febdcc2807c4f2ff72c5f9
importance: 6
confidence: 1
---
# Summary

Freefall.app has been installed to /Applications as a Developer ID signed build, replacing an old self-signed version, with LaunchServices cleaned of stale registrations. A notarization helper script is ready at ~/bin/freefall-notarize.sh but is blocked waiting for the App Store Connect API key Issuer ID UUID to be supplied via FREEFALL_NOTARY_ISSUER.

## Facts
- Freefall.app (11 MB, Developer ID build) installed at /Applications/Freefall.app, signed by Developer ID Application: David Carlton (Team BG856GB4D8, hardened runtime)
- Old self-signed version deleted; new copy ditto'd in preserving signature and timestamp
- LaunchServices cleaned: 7 stale registrations removed, /Applications/Freefall.app is now the sole registered Freefall; dev copy at app/build/Freefall.app unregistered
- Self-test passed: /Applications/Freefall.app/Contents/MacOS/Freefall --self-test returned "ok": true, "demo": "done"
- Notarization helper written at ~/bin/freefall-notarize.sh; requires FREEFALL_NOTARY_ISSUER env var (App Store Connect API key Issuer ID UUID)
- Default signing key: ~/.appstoreconnect/private_keys/AuthKey_A67SDP4QFK.p8 with key id A67SDP4QFK
- Current Gatekeeper status: rejected — source=Unnotarized Developer ID; notarization will staple and validate once issuer UUID is provided

## Concepts
- macOS app notarization
- Developer ID signing
- Gatekeeper
- spctl
- LaunchServices
- App Store Connect API

## Files
- `/Applications/Freefall.app`
- `/Applications/Freefall.app/Contents/MacOS/Freefall`
- `app/build/Freefall.app`
- `~/bin/freefall-notarize.sh`
- `~/.appstoreconnect/private_keys/AuthKey_A67SDP4QFK.p8`

_Importance: 6 · Confidence: 1_
