---
type: CommandRun
title: Diagnostic check of WarpOss app signing and logs
description: Inspecting binary signature, hash, disk space, and application logs
resource: agentmemory://observation/obs_mxoswjfw_efe846f5ed24
tags: ["macOS codesign", "adhoc signing", "binary integrity", "log analysis", "commandrun"]
timestamp: 2026-12-15T14:32:42.860696+00:00
source: agentmemory
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
importance: 4
confidence: 1
---
# Summary

A diagnostic command was run to verify the code signature and integrity of the WarpOss.app bundle. The check confirmed an adhoc signature and verified that recent logs contain no errors or panics, although the command returned exit code 1 (likely due to grep/pipe behavior).

## Facts
- The binary is adhoc signed: Signature=adhoc, TeamIdentifier=not set
- Binary CDHash: cde72f28ddec4b3dae81ceac00714a5f44eb8fbf
- Binary SHA256: 097ef00d2d325cbe1329cce11f3cc2a84e2fb64a7fbeabdf787a08fcfc6eb3b6
- Disk usage on root is 51% (13Gi free)
- No errors or panics found in ~/Library/Logs/warp-oss.log

## Concepts
- macOS codesign
- adhoc signing
- binary integrity
- log analysis

## Files
- `target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`
- `~/Library/Logs/warp-oss.log`

_Importance: 4 · Confidence: 1_
