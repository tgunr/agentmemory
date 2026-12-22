---
type: CommandRun
title: Cleaned stale LaunchServices registrations and verified Freefall.app
description: Ran lsregister cleanup, live registration check, and self-test for ai.freefall.app
resource: agentmemory://observation/obs_mxxib3ex_9145df53e9d5
tags: ["LaunchServices lsregister", "macOS app registration", "stale bundle cleanup", "Freefall.app self-test", "commandrun"]
timestamp: 2026-12-21T16:46:01.737171+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

The terminal command cleaned up stale LaunchServices registrations for Freefall.app that were pointing to temporary update directories, confirmed the live registration points to /Applications/Freefall.app, and verified the installed application passes its self-test with bundle, demo, and ok all reporting success.

## Facts
- Unregistered 7 stale Freefall.app entries from /private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/ff-update-*/Applications/Freefall.app
- Live registration for ai.freefall.app resolves to /Applications/Freefall.app
- Installed copy self-test passed: bundle=\"/Applications/Freefall.app\", demo=\"done\", ok=true
- Command duration 21807ms, exit code 0
- Command flagged for recursive delete (rm -rf cache directory) and auto-approved

## Concepts
- LaunchServices lsregister
- macOS app registration
- stale bundle cleanup
- Freefall.app self-test

## Files
- `/Applications/Freefall.app`
- `/Users/davec/.hermes/profiles/develop/cache/scratch/selftest-installed`

_Importance: 5 · Confidence: 1_
