---
type: CommandRun
title: Hermes computer-use doctor shows cua-driver version mismatch
description: Terminal diagnostic: doctor, permissions, status subcommands
resource: agentmemory://observation/obs_mv2ooi3g_7ce84e0e629f
tags: ["cua-driver version mismatch", "macOS TCC permissions", "Hermes computer-use driver", "commandrun"]
timestamp: 2026-10-10T17:44:08.858015+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

Ran hermes computer-use diagnostics to check driver health, permissions, and status. The doctor command revealed a version mismatch between the cua-driver daemon contract (0.8.0) and the SDK (0.7.0), causing health_report to fail. However, the status command shows the driver is installed at version 0.21.0 with the Hermes PM pin reporting runtime contract ready. TCC permissions (Accessibility, Screen Recording) are managed separately through the cua-driver's own macOS identity.

## Facts
- cua-driver health_report failed: daemon contract version 0.8.0 does not match SDK 0.7.0
- cua-driver installed at /Users/davec/.hermes/tools/cua-driver-0.21.0-darwin-arm64/CuaDriver.app/Contents/MacOS/cua-driver (0.21.0)
- Hermes PM pin reports "Runtime contract ready" despite daemon mismatch
- TCC grants attach to cua-driver identity com.trycua.driver, not terminal or Hermes app
- hermes computer-use permissions supports status (read-only) and grant (opens dialog) subcommands

## Concepts
- cua-driver version mismatch
- macOS TCC permissions
- Hermes computer-use driver

## Files
- `/Users/davec/.hermes/tools/cua-driver-0.21.0-darwin-arm64/CuaDriver.app/Contents/MacOS/cua-driver`

_Importance: 5 · Confidence: 1_
