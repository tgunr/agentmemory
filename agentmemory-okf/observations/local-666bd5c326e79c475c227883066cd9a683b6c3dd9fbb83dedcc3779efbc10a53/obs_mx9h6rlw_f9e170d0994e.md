---
type: CommandRun
title: Test deduplication logic for Apple Music track matching
description: Node.js inline script validating session/existing-library/sig matching
resource: agentmemory://observation/obs_mx9h6rlw_f9e170d0994e
tags: ["deduplication", "track matching", "signature normalization", "commandrun"]
timestamp: 2026-12-04T21:08:11.972964+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 4
confidence: 1
---
# Summary

A Node.js inline test validated the deduplication logic for the Apple Music fix. The candidate track 'Song Two' by Art (180s) correctly did not match any existing session or library entries, confirming no false-positive dedup. The signature comparison logic (normalized name, artist, duration) behaves as expected.

## Facts
- Working directory: /tmp/apple-music-fix
- Existing library keys: 'i.AB', '111', 'i.LOCAL'
- Existing signatures: song one/art/200000ms, my demo/me/90000ms
- Test track: id '112', name 'Song Two', artist 'Art', dur 180000ms
- Track is not in session seen-set and not in existing library keys
- Signature normalized to {nm:'song two', ar:'art', dur:180000}
- No existing signature matches: name differs for both; artist matches only first but dur diff 20000ms
- Script exited 0 with no errors

## Concepts
- deduplication
- track matching
- signature normalization

## Files
- `/tmp/apple-music-fix`

_Importance: 4 · Confidence: 1_
