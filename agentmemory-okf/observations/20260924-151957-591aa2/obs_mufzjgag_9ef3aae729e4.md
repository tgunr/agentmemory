---
type: CommandRun
title: List MacOS application binaries
description: Inspecting contents of OpenWarp.app
resource: agentmemory://observation/obs_mufzjgag_9ef3aae729e4
tags: ["macOS application bundle", "binary executable", "commandrun"]
timestamp: 2026-09-24T20:29:26.964343+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 2
confidence: 1
---
# Summary

The user executed an ls command to inspect the contents of the OpenWarp application's MacOS directory. This identifies the primary binary responsible for running the application.

## Facts
- The directory /Applications/OpenWarp.app/Contents/MacOS/ contains one executable
- The executable is named 'warp-oss'
- The file size is approximately 338 MB
- Permissions for 'warp-oss' are rwxr-xr-x

## Concepts
- macOS application bundle
- binary executable

## Files
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 2 · Confidence: 1_
