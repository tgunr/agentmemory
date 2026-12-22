---
type: CommandRun
title: Verified codesign of Freefall.app build artifact
description: Ran codesign -dvvv, designated requirement check, and deep strict verification on app/build/Freefall.app
resource: agentmemory://observation/obs_mxxi5kmb_e5bf7a399487
tags: ["codesign", "macOS app signing", "Developer ID", "designated requirement", "sealed resources", "commandrun"]
timestamp: 2026-12-21T16:41:44.099809+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Verified the code signature of the built Freefall.app bundle, confirming it is signed with a valid Developer ID, has a proper designated requirement, and passes deep strict verification. This ensures the macOS app is correctly signed and sealed for distribution.

## Facts
- Identifier=ai.freefall.app, Format=app bundle with Mach-O thin (arm64)
- Signed by Developer ID Application: David Carlton (BG856GB4D8), Apple Root CA chain, Timestamp Dec 21, 2026 10:41:31
- TeamIdentifier=BG856GB4D8, Runtime Version=14.0.0, Sealed Resources version=2 rules=13 files=2
- Designated requirement: identifier ai.freefall.app and anchor apple generic with certificate leaf OU=BG856GB4D8
- codesign --verify --deep --strict returned: valid on disk, satisfies its Designated Requirement
- Exit code 0, no error

## Concepts
- codesign
- macOS app signing
- Developer ID
- designated requirement
- sealed resources

## Files
- `app/build/Freefall.app`

_Importance: 5 · Confidence: 1_
