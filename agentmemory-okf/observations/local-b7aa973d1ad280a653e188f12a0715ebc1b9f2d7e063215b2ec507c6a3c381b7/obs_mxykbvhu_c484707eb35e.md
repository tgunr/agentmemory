---
type: CommandRun
title: himalaya message read fails due to invalid --no-headers flag
description: Terminal command attempted to read 5 email messages using himalaya CLI
resource: agentmemory://observation/obs_mxykbvhu_c484707eb35e
tags: ["himalaya CLI email client", "command line argument validation", "shell scripting loop", "commandrun"]
timestamp: 2026-12-22T10:30:23.538648+00:00
source: agentmemory
session_id: local-b7aa973d1ad280a653e188f12a0715ebc1b9f2d7e063215b2ec507c6a3c381b7
importance: 4
confidence: 1
---
# Summary

A shell loop attempted to read email messages 369932-369936 using himalaya CLI with the --no-headers option, but all five invocations failed because that flag is not recognized by the installed himalaya binary. The outer terminal command completed successfully, but the intended message-reading operation did not execute.

## Facts
- Command used himalaya message read with --no-headers flag on account default
- Five message IDs were targeted: 369936, 369935, 369934, 369933, 369932
- All attempts returned error: unexpected argument '--no-headers' found
- The --no-headers flag is not supported by this version of himalaya at /opt/homebrew/bin/himalaya
- Command exit code was 0, duration 228ms, no system error

## Concepts
- himalaya CLI email client
- command line argument validation
- shell scripting loop

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
