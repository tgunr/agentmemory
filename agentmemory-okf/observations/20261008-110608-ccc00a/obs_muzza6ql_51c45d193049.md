---
type: CommandRun
title: Checked Ring motion MP4s for missing fixed outputs
description: Diagnostic file existence check in ~/Downloads/Eviction
resource: agentmemory://observation/obs_muzza6ql_51c45d193049
tags: ["Ring camera videos", "motion MP4 verification", "_fixed.mp4 outputs", "file existence checks", "shell find", "commandrun"]
timestamp: 2026-10-08T20:17:38.201525+00:00
source: agentmemory
session_id: 20261008_110608_ccc00a
importance: 3
confidence: 1
---
# Summary

A terminal diagnostic in ~/Downloads/Eviction confirmed both previously failing Ring motion MP4s are present: one 35M and one 2.8M. Searches for fixed outputs matching the two timestamps found none, but a broader search found exactly two *_fixed.mp4 files anywhere under ring-downloads. This suggests the originals are available while the expected fixed outputs for those clips have not yet been produced.

## Facts
- The command ran in ~/Downloads/Eviction and checked two Ring motion files under ring-downloads/Barn-2026-09-20/.
- ring-downloads/Barn-2026-09-20/Barn_2026-09-20T23-28-05-119Z_motion_7687763332745601061.mp4 exists and is 35M.
- ring-downloads/Barn-2026-09-20/Barn_2_2026-09-20T14-42-10-713Z_motion_7687627805685459431.mp4 exists and is 2.8M.
- Searches for fixed outputs matching the 23-28-05 and 14-42-10 timestamps returned no results.
- A broader find for *_fixed.mp4 under ring-downloads returned a count of 2.
- The terminal command exited with code 0.

## Concepts
- Ring camera videos
- motion MP4 verification
- _fixed.mp4 outputs
- file existence checks
- shell find

## Files
- `ring-downloads/Barn-2026-09-20/Barn_2026-09-20T23-28-05-119Z_motion_7687763332745601061.mp4`
- `ring-downloads/Barn-2026-09-20/Barn_2_2026-09-20T14-42-10-713Z_motion_7687627805685459431.mp4`

_Importance: 3 · Confidence: 1_
