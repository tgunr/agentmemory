---
type: CommandRun
title: A/B test shows tab-only STL identical to base STL
description: Ran /tmp/tab_ab.sh comparing base vs tab-only mesh exports
resource: agentmemory://observation/obs_mstfthv9_878d02b1fa4f
tags: ["STL mesh comparison", "MD5 checksum verification", "A/B geometry test", "no-op feature code path", "vertex count validation", "commandrun"]
timestamp: 2026-08-14T21:06:45.042553+00:00
source: agentmemory
session_id: 20260814_154410_b679c8
importance: 6
confidence: 1
---
# Summary

The A/B comparison script produced bit-identical STL meshes for the base and "tab-only" variants, with matching vertex counts (19686) and matching MD5 hashes. This indicates the tab feature/code path is not being applied or is being optimized/no-op'd during mesh generation, so the intended geometry change is silently absent.

## Facts
- Command: bash /tmp/tab_ab.sh, timeout 300s, exit_code 0
- base verts=19686; tab-only verts=19686 (identical vertex counts)
- MD5 (/tmp/tab_base.stl) = 61f522682f4e579b8637b0233398260d
- MD5 (/tmp/tab_only.stl) = 61f522682f4e579b8637b0233398260d (byte-identical outputs)
- Both MD5 hashes are the same, proving the tab geometry contributes zero changes

## Concepts
- STL mesh comparison
- MD5 checksum verification
- A/B geometry test
- no-op feature code path
- vertex count validation

## Files
- `/tmp/tab_ab.sh`
- `/tmp/tab_base.stl`
- `/tmp/tab_only.stl`

_Importance: 6 · Confidence: 1_
