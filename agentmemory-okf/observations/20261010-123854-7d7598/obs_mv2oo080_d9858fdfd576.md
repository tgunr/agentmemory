---
type: CommandRun
title: cua-driver 0.21.0 discovered and inspected
description: Terminal check of cua-driver binary, help output, and related Hermes tooling
resource: agentmemory://observation/obs_mv2oo080_d9858fdfd576
tags: ["cua-driver", "computer-use automation", "macOS Accessibility permissions", "Screen Recording", "agent skills", "update channel stable/nightly", "commandrun"]
timestamp: 2026-10-10T17:43:45.691936+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to locate and inspect cua-driver and related Hermes computer-use tooling. Found cua-driver 0.21.0 installed under the user's Hermes tools directory with extensive subcommands for permissions, updates, skills, and agent authorization. Output was truncated before the hermes computer-use help and directory listing could be observed.

## Facts
- cua-driver binary located at /Users/davec/.hermes/tools/cua-driver-0.21.0-darwin-arm64/CuaDriver.app/Contents/MacOS/cua-driver
- cua-driver version 0.21.0 — cross-platform computer-use automation driver, bundle identity com.trycua.driver
- Subcommands include: mcp, list-tools, describe, call, serve, stop, revoke, status, config, telemetry, recording, update, check-update, doctor, diagnose, permissions, autostart, skills, manifest, channel, cursor-theme, sessions, history
- macOS permissions subcommand reports/grants Accessibility + Screen Recording and Tahoe's direct-capture consent; status is read-only, grant triggers LaunchServices dialogs
- Update channel supports stable/nightly via cua-driver channel set and update --apply
- Skills subcommand manages agent skill packs for Claude Code, Codex, Prime Agent, OpenClaw, OpenCode via GitHub Releases symlinks
- serve supports --permission-mode standard/bounded/unrestricted and --grant existing-profile
- Command output was truncated; hermes computer-use --help, ls -la ~/.hermes/computer-use/, and log show results were not visible

## Concepts
- cua-driver
- computer-use automation
- macOS Accessibility permissions
- Screen Recording
- agent skills
- update channel stable/nightly

## Files
- `/Users/davec/.hermes/tools/cua-driver-0.21.0-darwin-arm64/CuaDriver.app/Contents/MacOS/cua-driver`

_Importance: 5 · Confidence: 1_
