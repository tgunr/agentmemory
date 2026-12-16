---
type: CommandRun
title: Inspect WarpOss.app code signature and running processes
description: Checking macOS app signing status and active warp-oss instances
resource: agentmemory://observation/obs_mxosy21w_a595dd99e405
tags: ["macOS codesign", "adhoc signature", "SHA256 checksum", "process monitoring", "commandrun"]
timestamp: 2026-12-15T14:33:53.636070+00:00
source: agentmemory
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
importance: 4
confidence: 1
---
# Summary

Executed a compound command to verify the code signing status of the WarpOss macOS bundle and check for running processes. The results show the app is ad-hoc signed and two processes are active.

## Facts
- The application target/debug/bundle/osx/WarpOss.app has an 'adhoc' signature.
- CDHash is f5cef631baeb77b1c12b839043c57418e9dee126.
- The SHA256 checksum for the executable is 02af14f52d014f07b31d4e2970d7f33cfaafa570ef7b1498da490ced06ee7ec7.
- Two instances of warp-oss are currently running: PID 12366 (uptime 13:48) and PID 12412 (uptime 13:43).

## Concepts
- macOS codesign
- adhoc signature
- SHA256 checksum
- process monitoring

## Files
- `target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`

_Importance: 4 · Confidence: 1_
