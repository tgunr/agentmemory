---
type: CommandRun
title: SHA-256 comparison of OpenWarp binaries
description: Ran shasum -a 256 on installed app and local debug build
resource: agentmemory://observation/obs_mumz55fu_d800f3246d1a
tags: ["SHA-256 checksum", "binary comparison", "debug build vs release build", "commandrun"]
timestamp: 2026-09-29T17:52:42.950835+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 5
confidence: 1
---
# Summary

Computed SHA-256 checksums for both the installed OpenWarp application binary and the local debug build in /Users/davec/Desktop/openwarp. The differing hashes confirm the debug build does not match the released application binary.

## Facts
- /Applications/OpenWarp.app/Contents/MacOS/warp-oss hash: 527969912246c55a11a611fcdbe4c32fcfe4a4fa94863db0fa8b0c1bc9d8f8af
- target/debug/warp-oss hash: c86d64316bb9d1fd35f9ea71cbb37c2a67667d0cf8699826994d2fa206878498
- The two binaries have different SHA-256 checksums, so they are not identical builds
- Command exit code was 0 with no errors

## Concepts
- SHA-256 checksum
- binary comparison
- debug build vs release build

## Files
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`
- `target/debug/warp-oss`

_Importance: 5 · Confidence: 1_
