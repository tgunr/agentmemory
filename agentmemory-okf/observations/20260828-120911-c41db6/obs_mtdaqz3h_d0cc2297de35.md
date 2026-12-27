---
type: CommandRun
title: Check Hermes app sandboxing and SSH_AUTH_SOCK inheritance
description: macOS terminal inspection of /Applications/Hermes.app
resource: agentmemory://observation/obs_mtdaqz3h_d0cc2297de35
tags: ["macOS App Sandbox", "codesign entitlements", "SSH_AUTH_SOCK inheritance", "sandbox-exec", "commandrun"]
timestamp: 2026-08-28T18:40:12.842636+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Ran a terminal inspection to determine whether the Hermes app is sandboxed and whether it inherits SSH_AUTH_SOCK. The codesign entitlements check returned no sandbox-related entitlements, suggesting the app may not be App Sandbox restricted. The app is running (PID 45917) and does inherit SSH_AUTH_SOCK from the launchd environment, which is relevant for SSH agent forwarding capabilities.

## Facts
- Hermes app binary located at /Applications/Hermes.app/Contents/MacOS/Hermes, owned by davec:staff, 33968 bytes
- No sandbox entitlements found via codesign grep for sandbox/network/com.apple.security
- Hermes process running with PID 45917
- sandbox-exec command is available on the system
- SSH_AUTH_SOCK=/var/run/com.apple.launchd.ONVL1qT25T/Listeners is present in the Hermes app environment
- launchctl procinfo returned n/a for the process

## Concepts
- macOS App Sandbox
- codesign entitlements
- SSH_AUTH_SOCK inheritance
- sandbox-exec

## Files
- `/Applications/Hermes.app/Contents/MacOS/Hermes`

_Importance: 5 · Confidence: 1_
