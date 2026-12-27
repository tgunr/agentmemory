---
type: CommandRun
title: Checked build artifact target/debug/warp-oss
description: Verified binary exists after 45s wait
resource: agentmemory://observation/obs_mumz6cvz_b859a4d6259c
tags: ["Rust build", "debug binary", "openwarp", "commandrun"]
timestamp: 2026-09-29T17:53:39.254502+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

Waited 45 seconds for the build to complete, then verified that the target/debug/warp-oss binary exists. The binary is approximately 809 MB with executable permissions, confirming the debug build succeeded.

## Facts
- File target/debug/warp-oss exists with executable permissions (-rwxr-xr-x)
- File size is 809221016 bytes (~809 MB)
- File modification timestamp Sep 22 04:22
- Command exit code 0

## Concepts
- Rust build
- debug binary
- openwarp

## Files
- `target/debug/warp-oss`

_Importance: 3 · Confidence: 1_
