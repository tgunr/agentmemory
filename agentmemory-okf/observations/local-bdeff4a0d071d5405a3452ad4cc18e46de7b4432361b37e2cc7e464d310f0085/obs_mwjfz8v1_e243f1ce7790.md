---
type: CommandRun
title: cua-driver list_apps and CLI help exploration
description: Cross-platform computer-use automation driver version 0.28.2
resource: agentmemory://observation/obs_mwjfz8v1_e243f1ce7790
tags: ["computer-use automation", "CuaDriver CLI", "macOS app enumeration", "Accessibility permissions", "Screen Recording", "commandrun"]
timestamp: 2026-11-16T15:52:20.797170+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 3
confidence: 1
---
# Summary

Ran cua-driver list_apps and cua-driver --help to inspect the CLI. The command enumerated running macOS applications with bundle IDs and process details, and the help output revealed the full subcommand set including MCP, permissions, update channels, and Windows autostart. This confirms the driver's surface area for computer-use automation and permission management.

## Facts
- cua-driver version 0.28.2 — cross-platform computer-use automation driver
- list_apps returned JSON listing desktop apps including Safari (bundle_id com.apple.Safari, running true, pid 3538, launch_path /Applications/Safari.app) and Factor (bundle_id org.factorcode.Factor)
- CLI subcommands include mcp, list-tools, describe, call, serve, stop, revoke, status, config, telemetry, recording, update, check-update, doctor, diagnose, permissions, autostart, skills, manifest, channel, cursor-theme, sessions, history
- permissions subcommands: status (read-only Accessibility + Screen Recording report) and grant (launches via LaunchServices and requests Accessibility, Screen Recording, and Tahoe direct-capture consent)
- update subcommands: check-update (--json, --no-cache) and update (--apply, --json); channel subcommands: status and set stable|nightly
- autostart is Windows-only, registering a logon Scheduled Task for serve

## Concepts
- computer-use automation
- CuaDriver CLI
- macOS app enumeration
- Accessibility permissions
- Screen Recording

_Importance: 3 · Confidence: 1_
