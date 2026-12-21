---
type: CommandRun
title: SSH pro.local reports Hermes desktop processes
description: Diagnostic check of Hermes desktop app processes on a remote Mac
resource: agentmemory://observation/obs_mxly5i58_1ca02e7f6bf4
tags: ["Hermes desktop app", "macOS process inspection", "SSH remote diagnostics", "Chromium helper processes", "gateway.lock", "commandrun"]
timestamp: 2026-12-13T14:36:20.636063+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 3
confidence: 1
---
# Summary

A diagnostic SSH command connected to 192.168.88.128 and returned hostname pro.local. It confirmed the Hermes macOS desktop app and multiple helper and renderer processes are running from the release mac-arm64 bundle under /Users/davec/.hermes. The output was truncated before showing gateway.lock contents, so lock state remains unverified.

## Facts
- SSH to davec@192.168.88.128 succeeded with ConnectTimeout=8 and BatchMode=yes; the host key warning added 192.168.88.128 with ED25519 to known hosts.
- Remote hostname returned pro.local.
- The tool call returned status ok with no error.
- pgrep found the Hermes desktop app main process at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes with PID 30738.
- Running Hermes-related child processes included GPU helper PID 30740, network utility PID 30741, and renderer PID 30770 using the same app bundle and /Users/davec/Library/Application Support/Hermes user-data-dir.
- The command also attempted to inspect ~/.hermes/gateway.lock and list Hermes processes via ps; output was truncated by head -50, so gateway.lock contents were not confirmed.

## Concepts
- Hermes desktop app
- macOS process inspection
- SSH remote diagnostics
- Chromium helper processes
- gateway.lock

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Users/davec/.hermes/gateway.lock`

_Importance: 3 · Confidence: 1_
