---
type: CommandRun
title: Installed and code-signed Freefall.app to /Applications
description: macOS app deployment via ditto and codesign verification
resource: agentmemory://observation/obs_mxxi9w4j_01efbea8b926
tags: ["macOS code signing", "codesign --verify --deep --strict", "ditto app deployment", "Developer ID", "commandrun"]
timestamp: 2026-12-21T16:45:05.635832+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A shell script removed the existing /Applications/Freefall.app, copied the freshly built app from app/build/Freefall.app using ditto, and verified its code signature. The signature is valid under David Carlton's Developer ID (Team BG856GB4D8) with bundle identifier ai.freefall.app, confirming a successful local install.

## Facts
- Command copied app/build/Freefall.app to /Applications/Freefall.app using ditto
- Exit code 0, status ok, duration 1733 ms
- Code signing: Identifier=ai.freefall.app, TeamIdentifier=BG856GB4D8
- Signing authority chain: Developer ID Application: David Carlton (BG856GB4D8) → Developer ID Certification Authority → Apple Root CA
- codesign --verify --deep --strict returned verify: OK
- Runtime Version=14.0.0, CodeDirectory flags=0x10000(runtime)
- Command was flagged for recursive delete (rm -rf) and auto-approved by smart approval

## Concepts
- macOS code signing
- codesign --verify --deep --strict
- ditto app deployment
- Developer ID

## Files
- `/Users/davec/Work/freefall/app/build/Freefall.app`
- `/Applications/Freefall.app`

_Importance: 5 · Confidence: 1_
