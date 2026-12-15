---
type: CommandRun
title: Debug filename pattern matching issue
description: Investigating why 'rm' receives unexpected flags from variable expansion
resource: agentmemory://observation/obs_muzzio0j_6c1b2cf2929a
tags: ["shell parameter expansion", "command line argument parsing", "filename collision with flags", "commandrun"]
timestamp: 2026-10-08T20:24:13.775707+00:00
source: agentmemory
session_id: 20261008_110608_ccc00a
importance: 5
confidence: 1
---
# Summary

A shell script is failing because filenames containing substrings like '-o' (found in 'on_demand') are likely being passed to 'rm' without '--', causing 'rm' to interpret the filename as an option. The investigation confirmed that files with 'on_demand' in their name are being flagged.

## Facts
- The error `rm: illegal option -- o` suggests a filename containing `-o` is being interpreted as a command-line flag.
- The debug script checks if `${F%.mp4}` correctly strips extensions and if the resulting `$OUT` contains patterns like `*-o*` or `*-d*`.
- The test output shows files containing `on_demand` (e.g., `...on_demand_..._fixed.mp4`) are triggering the "SUSPECT" log.

## Concepts
- shell parameter expansion
- command line argument parsing
- filename collision with flags

## Files
- `~/Downloads/Eviction/ring-downloads`

_Importance: 5 · Confidence: 1_
