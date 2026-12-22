---
type: discovery
title: Explored macOS code signing logic in freefall bundle.sh
description: Ran ls + grep on app/scripts/bundle.sh to understand signing modes
resource: agentmemory://observation/obs_mxxi3cdd_a588b8f1c19f
tags: ["macOS code signing", "codesign entitlements runtime", "adhoc vs stable signing identity", "local-identity.sh keychain", "discovery"]
timestamp: 2026-12-21T16:40:00.097940+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Investigated the code signing flow in the freefall project by listing app/scripts and grepping bundle.sh for SIGNING/identity/codesign references. Discovered the project supports adhoc (default) and stable signing modes, with stable mode preferring a locally created "Freefall Local Signing" identity managed by local-identity.sh, falling back to Apple Development identities found via security find-identity. This matters for understanding how macOS app binaries are signed and how identity switching affects keychain grants.

## Facts
- Working directory: /Users/davec/Work/freefall
- app/scripts contains bundle.sh, local-identity.sh, make_icon.swift, and various e2e/test scripts
- bundle.sh uses FREEFALL_SIGNING env var (default "adhoc"); valid values are "adhoc" or "stable"
- FREEFALL_LOCAL_SIGN=1 forces SIGNING=stable
- stable mode queries "security find-identity -v -p codesigning" and prefers a local identity "Freefall Local Signing" from local-identity.sh/keychain $LOCAL_KC
- Adhoc signing uses: codesign --force --options runtime --entitlements "$ents" --sign - "$app"
- Client binary signed with: codesign --force --options runtime --sign - "$OUT/freefall-client"
- make forget-signing removes the local identity
- Developer ID signing documented in docs/app.md via FREEFALL_SIGN_ID

## Concepts
- macOS code signing
- codesign entitlements runtime
- adhoc vs stable signing identity
- local-identity.sh keychain

## Files
- `/Users/davec/Work/freefall/app/scripts/bundle.sh`
- `/Users/davec/Work/freefall/app/scripts/local-identity.sh`
- `/Users/davec/Work/freefall/docs/app.md`

_Importance: 5 · Confidence: 1_
