---
type: CommandRun
title: Verified debug binary exists after wait
description: openwarp debug build artifact check
resource: agentmemory://observation/obs_mumzbo88_24a05301a9aa
tags: ["Rust build artifact", "debug binary", "commandrun"]
timestamp: 2026-09-29T17:57:47.221150+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 2
confidence: 1
---
# Summary

A 240-second wait completed and confirmed the debug binary `target/debug/warp-oss` was produced by the openwarp build. The artifact is present and executable at ~777MB.

## Facts
- Command slept 240s then ran `ls -la target/debug/warp-oss`
- File exists: target/debug/warp-oss, size 814696568 bytes (~777MB)
- Permissions -rwx------@, owner davec, modified Sep 29 12:56
- Exit code 0, no error

## Concepts
- Rust build artifact
- debug binary

## Files
- `target/debug/warp-oss`

_Importance: 2 · Confidence: 1_
