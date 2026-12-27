---
type: CommandRun
title: hermes computer-use help and doctor checks
description: Verified cua-driver installation health for the computer_use toolset
resource: agentmemory://observation/obs_mtd7ppbm_72c83df3a0e8
tags: ["hermes CLI", "cua-driver", "computer_use toolset", "macOS TCC permissions", "health_report MCP tool", "commandrun"]
timestamp: 2026-08-28T17:15:14.670732+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Ran `hermes computer-use --help` and `hermes computer-use doctor` to inspect the cua-driver management CLI and verify its health. The driver is installed, on PATH, and all TCC/AX permissions are granted on macOS 27.0 arm64, confirming the computer_use toolset's underlying binary is operational.

## Facts
- `hermes computer-use` manages the cua-driver binary used by the `computer_use` toolset
- Subcommands: install, status, doctor, permissions
- cua-driver 0.22.2 installed on darwin at /Users/davec/.local/bin/cua-driver
- Bundle identity: com.trycua.driver at /Applications/CuaDriver.app/Contents/MacOS/cua-driver
- Doctor checks all pass: binary version, platform (macOS 27.0 arm64), MCP session active, TCC accessibility, TCC screen recording, AX capability
- screen_capture_capability was skipped because health_report is read-only; `cua-driver permissions grant` needed to verify explicitly

## Concepts
- hermes CLI
- cua-driver
- computer_use toolset
- macOS TCC permissions
- health_report MCP tool

## Files
- `/Users/davec/.local/bin/cua-driver`
- `/Applications/CuaDriver.app/Contents/MacOS/cua-driver`

_Importance: 4 · Confidence: 1_
