---
type: CommandRun
title: Verified macOS code signatures for Freefall build and /Applications copy
description: codesign -dvvv comparison of two Freefall.app copies
resource: agentmemory://observation/obs_mxxhpiq3_97d89085853f
tags: ["macOS code signing", "codesign", "CDHash", "app bundle verification", "local code signing", "commandrun"]
timestamp: 2026-12-21T16:29:15.147183+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 6
confidence: 1
---
# Summary

The agent compared macOS code signatures of the built Freefall.app and the installed /Applications/Freefall.app using codesign -dvvv filtered by relevant fields. Both are signed with Freefall Local Signing and have runtime flags, but their CDHashes differ, so the copies are not identical in signed content or metadata. This matters for verifying distribution or deployment consistency.

## Facts
- Build app /Users/davec/Work/freefall/app/build/Freefall.app has Identifier=ai.freefall.app and Authority=Freefall Local Signing with TeamIdentifier=not set and flags=0x10000(runtime).
- Build app CDHash=a4626a6b731cb55c74e131b2c405d827397302a0 and CandidateCDHashFull sha256=a4626a6b731cb55c74e131b2c405d827397302a02afc72e3495b11a997b891bc.
- /Applications/Freefall.app has same Identifier=ai.freefall.app, Authority=Freefall Local Signing, TeamIdentifier=not set, and flags=0x10000(runtime).
- /Applications copy CDHash=f270206a6e84fb75bda0de549b0175ce3004cb00 and CandidateCDHashFull sha256=f270206a6e84fb75bda0de549b0175ce3004cb002cc18ae63e252876a0f06b52.
- Both code directories report v=20500, size=20528, hashes=631+7, location=embedded, Signature size=1705, and Sealed Resources version=2 rules=13 files=2.
- Command exited with code 0 and no error.

## Concepts
- macOS code signing
- codesign
- CDHash
- app bundle verification
- local code signing

## Files
- `/Users/davec/Work/freefall/app/build/Freefall.app`
- `/Applications/Freefall.app`

_Importance: 6 · Confidence: 1_
