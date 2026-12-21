---
type: CommandRun
title: Compared codesigning of installed vs build Freefall.app
description: Verified bundle identifier and team ID match between /Applications and build output
resource: agentmemory://observation/obs_mxw23sq7_2da9bb0f6c0f
tags: ["codesigning", "macOS app bundle", "bundle identifier", "TeamIdentifier", "commandrun"]
timestamp: 2026-12-20T16:24:41.263755+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command compared the code signing identity of the installed Freefall.app against a freshly built copy. Both bundles share the same bundle identifier (ai.freefall.app) and have no team identifier set, indicating they are unsigned or ad-hoc signed consistently. No Freefall process was currently running.

## Facts
- Command exited with code 0 and no error
- /Applications/Freefall.app has Identifier=ai.freefall.app, TeamIdentifier=not set
- /Users/davec/Work/freefall/app/build/Freefall.app has Identifier=ai.freefall.app, TeamIdentifier=not set
- No running Freefall process was found (pgrep returned empty)
- Command duration was 744 ms

## Concepts
- codesigning
- macOS app bundle
- bundle identifier
- TeamIdentifier

## Files
- `/Applications/Freefall.app`
- `/Users/davec/Work/freefall/app/build/Freefall.app`

_Importance: 4 · Confidence: 1_
