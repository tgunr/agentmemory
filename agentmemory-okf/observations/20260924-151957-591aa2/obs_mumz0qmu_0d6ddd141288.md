---
type: CommandRun
title: Find Rust files newer than OpenWarp binary
description: Ran in /Users/davec/Desktop/openwarp comparing app/crates against compiled binary
resource: agentmemory://observation/obs_mumz0qmu_0d6ddd141288
tags: ["file modification timestamp comparison", "Rust source file discovery", "build staleness check", "commandrun"]
timestamp: 2026-09-29T17:49:17.139274+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 5
confidence: 1
---
# Summary

A terminal command identified 76 Rust source files in the openwarp project that have modification times newer than the compiled OpenWarp binary, indicating the binary is out of date relative to recent source changes across UI, workspace, terminal, server, and AI modules.

## Facts
- Command searched app and crates directories for *.rs files newer than /Applications/OpenWarp.app/Contents/MacOS/warp-oss
- Total count of newer Rust files: 76
- First 20 files include app/src/ui_components/agent_icon_tests.rs, app/src/workspace/action.rs, app/src/terminal/model/session.rs, app/src/server/server_api/harness_usage/wire.rs, app/src/ai/agent_sdk/driver/harness/gemini.rs, among others
- Exit code 0, no errors

## Concepts
- file modification timestamp comparison
- Rust source file discovery
- build staleness check

## Files
- `/Users/davec/Desktop/openwarp`
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 5 · Confidence: 1_
