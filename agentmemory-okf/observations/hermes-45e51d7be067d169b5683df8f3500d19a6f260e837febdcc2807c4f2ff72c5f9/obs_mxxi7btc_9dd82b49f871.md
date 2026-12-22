---
type: conversation
title: Signed Freefall app with Apple Developer ID
description: post_tool_use hook: code signing and notarization status
resource: agentmemory://observation/obs_mxxi7btc_9dd82b49f871
tags: ["code signing", "Apple Developer ID", "notarization", "notarytool", "hardened runtime", "entitlements", "conversation"]
timestamp: 2026-12-21T16:43:06Z
source: agentmemory
session_id: hermes-45e51d7be067d169b5683df8f3500d19a6f260e837febdcc2807c4f2ff72c5f9
importance: 7
confidence: 1
---
# Summary

The Freefall macOS app was code signed with a Developer ID for David Carlton (Team BG856GB4D8) using the repo's existing build hook. Verification passed, entitlements survived, and the app runs successfully under the new signature. Notarization remains incomplete because the notarytool issuer UUID is missing; next step is storing notary credentials and running scripts/build_dmg.sh to sign, notarize, and staple the app and DMG.

## Facts
- App signed with Developer ID Application: David Carlton (BG856GB4D8), TeamIdentifier=BG856GB4D8
- Build command: FREEFALL_SIGN_ID="Developer ID Application: David Carlton (BG856GB4D8)" make app
- codesign --verify --deep --strict passed; valid on disk, satisfies Designated Requirement
- Entitlements survived: audio-input, apple-events, sandbox false; hardened runtime enabled
- FixtureApp.app and freefall-client signed with same identity
- Freefall --self-test returned "ok": true, "demo": "done"
- Notarization not done; Gatekeeper: rejected — source=Unnotarized Developer ID
- App Store Connect key at ~/.appstoreconnect/private_keys/AuthKey_A67SDP4QFK.p8; notarytool needs issuer UUID
- Credential store command: xcrun notarytool store-credentials FREEFALL_NOTARY --apple-id you@example.com --team-id BG856GB4D8
- Full pipeline: FREEFALL_SIGN_ID=... FREEFALL_NOTARY_PROFILE=FREEFALL_NOTARY scripts/build_dmg.sh

## Concepts
- code signing
- Apple Developer ID
- notarization
- notarytool
- hardened runtime
- entitlements

## Files
- `app/build/Freefall.app`
- `~/.appstoreconnect/private_keys/AuthKey_A67SDP4QFK.p8`
- `FixtureApp.app`
- `freefall-client`
- `scripts/build_dmg.sh`

_Importance: 7 · Confidence: 1_
