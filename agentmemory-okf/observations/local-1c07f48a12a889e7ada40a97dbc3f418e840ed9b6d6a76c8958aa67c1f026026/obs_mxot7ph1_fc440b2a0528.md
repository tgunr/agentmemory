---
type: Error
title: Terminal command timeout during keychain inspection
description: Attempt to dump keychain and verify cdhash in ACL failed
resource: agentmemory://observation/obs_mxot7ph1_fc440b2a0528
tags: ["macOS keychain", "cdhash", "ACL (Access Control List)", "command timeout", "security dump-keychain", "error"]
timestamp: 2026-12-15T14:41:23.893731+00:00
source: agentmemory
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
importance: 4
confidence: 1
---
# Summary

An attempt to inspect the macOS keychain for a specific service (dev.warp.WarpOss) and verify its code signing requirements (cdhash) in the Access Control List (ACL) timed out. The command hit the 180s limit before completion.

## Facts
- Command: security dump-keychain -a 2>/dev/null | awk ...
- Exit code: 124 (timeout)
- Timeout duration: 180 seconds
- Identified cdhash: f5cef631baeb77b1c12b839043c57418e9dee126
- Target service: dev.warp.WarpOss

## Concepts
- macOS keychain
- cdhash
- ACL (Access Control List)
- command timeout
- security dump-keychain

_Importance: 4 · Confidence: 1_
