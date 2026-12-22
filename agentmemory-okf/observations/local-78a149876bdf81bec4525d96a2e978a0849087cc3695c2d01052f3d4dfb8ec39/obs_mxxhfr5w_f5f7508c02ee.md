---
type: CommandRun
title: Checked Freefall app bundle frameworks and Swift build artifacts
description: Diagnostic terminal command in /Users/davec/Work/freefall exited 1 because expected paths were missing
resource: agentmemory://observation/obs_mxxhfr5w_f5f7508c02ee
tags: ["Swift Package Manager build", "macOS app bundle", "build intermediates", "debug/release products", "commandrun"]
timestamp: 2026-12-21T16:21:39.524040+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

A diagnostic command checked for app bundle frameworks and Swift build artifacts, then examined build timestamps and object files. It failed with exit 1 because the app bundle Frameworks path and debug binary did not exist, so build outputs appear to be under out/Products rather than app/build or app/.build/debug.

## Facts
- Command ran in /Users/davec/Work/freefall; first check for app/build/Freefall.app/Contents/Frameworks produced no output.
- app/.build contains symlinks debug -> out/Products/Debug and release -> out/Products/Release, plus a test-scratch directory and CACHEDIR.TAG.
- Release intermediates exist under app/.build/out/Intermediates.noindex/Freefall.build/Release/FreefallClient-t.build/Objects-normal/arm64/ for ClientSession.o, Speech.o, and AX.o.
- No app/.build/debug/Freefall binary was listed, indicating the debug build output path is not where expected.

## Concepts
- Swift Package Manager build
- macOS app bundle
- build intermediates
- debug/release products

## Files
- `/Users/davec/Work/freefall/app/.build`
- `/Users/davec/Work/freefall/app/.build/out/Intermediates.noindex/Freefall.build/Release/FreefallClient-t.build/Objects-normal/arm64/ClientSession.o`
- `/Users/davec/Work/freefall/app/.build/out/Intermediates.noindex/Freefall.build/Release/FreefallClient-t.build/Objects-normal/arm64/Speech.o`
- `/Users/davec/Work/freefall/app/.build/out/Intermediates.noindex/Freefall.build/Release/FreefallClient-t.build/Objects-normal/arm64/AX.o`

_Importance: 3 · Confidence: 1_
