---
type: discovery
title: Dedupe signature matching produces false positives
description: Debug run in /tmp/apple-music-fix reveals all tracks report sigMatch=true
resource: agentmemory://observation/obs_mx9h6ii6_b294973ac78b
tags: ["deduplication", "false positive matching", "signature comparison", "discovery"]
timestamp: 2026-12-04T21:08:00.174375+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 6
confidence: 1
---
# Summary

A debug run of the dedupe logic shows the name+duration signature check matches every track, including clearly distinct titles like "Different Song", causing incorrect skips and a FAIL. The id-based key check behaves correctly, so the bug is in the signature/normalization comparison, not the key set.

## Facts
- Test command appended debug logging to test-dedupe.js and ran node test-dedupe.js
- Result: toAdd = 112:Song Two | 999:Song One (Remastered) | 114:Different Song; skipped = 3; FAIL
- sigMatch returned true for every track, including 113 "song one" and 114 "Different Song"
- existingKeys.has(id) correctly true only for track 111
- Signature comparison uses normalized name plus duration within 3000ms tolerance

## Concepts
- deduplication
- false positive matching
- signature comparison

## Files
- `/tmp/apple-music-fix/test-dedupe.js`

_Importance: 6 · Confidence: 1_
