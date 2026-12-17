---
type: CommandRun
title: Inspect KiloUsageBar service and executable
description: Checking launchd service status and binary metadata
resource: agentmemory://observation/obs_munyjm7a_1ebc74bbee4b
tags: ["launchctl", "Mach-O", "codesign", "arm64", "adhoc signing", "commandrun"]
timestamp: 2026-09-30T10:23:44.418953+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

The command attempted to verify if the KiloUsageBar service is running via launchctl and inspect its binary properties. The service is currently not registered in the user's GUI domain, but the script file exists as a valid arm64 executable.

## Facts
- Service "com.davec.kilousagebar" was not found in the current user's GUI domain.
- Executable path: /Users/davec/.hermes/scripts/KiloUsageBar
- Binary is a Mach-O 64-bit arm64 executable.
- Code signature is adhoc (adhoc,linker-signed) with identifier KiloUsageBar.new.

## Concepts
- launchctl
- Mach-O
- codesign
- arm64
- adhoc signing

## Files
- `~/.hermes/scripts/KiloUsageBar`

_Importance: 4 · Confidence: 1_
