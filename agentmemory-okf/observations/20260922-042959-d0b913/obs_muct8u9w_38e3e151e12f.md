---
type: CommandRun
title: OpenWarp keychain and auth log diagnostics
description: Inspected macOS Keychain entries and /Users/davec/Library/Logs/openwarp.log for provider credentials and 401 errors.
resource: agentmemory://observation/obs_muct8u9w_38e3e151e12f
tags: ["macOS Keychain", "security find-generic-password", "OpenWarp", "API authentication", "HTTP 401", "INVALID_TOKEN", "byop-diag logging", "request logging", "commandrun"]
timestamp: 2026-09-22T15:09:55.647819+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 6
confidence: 1
---
# Summary

A terminal diagnostic checked whether provider credentials exist in macOS Keychain and whether the OpenWarp log contains authentication failures. It found one Keychain secret entry and repeated 401 INVALID_TOKEN errors, pointing to an invalid or expired session/token at request time.

## Facts
- Keychain lookup found dev.openwarp.OpenWarp / AgentProviderSecrets with a value of 1326 characters.
- Only one Keychain entry matched the scanned app/attribute combinations across dev.openwarp.OpenWarp, dev.warp.WarpOss, dev.warp.Warp-Stable, and dev.warp.Warp-Preview.
- Logs show repeated HTTP 401 responses with code INVALID_TOKEN and message "Your authentication token is invalid. Please sign in again." and error_type authentication_required.
- [byop-diag] logged full_request_json and full_request_json_on_error for chat requests containing repeated user messages with content "hello" around 2026-09-22T15:00:25Z to 15:00:27Z.
- The grep excluded lines containing SaveAgentProviderEdits and truncated log lines to 240 characters. The diagnostic command exited with code 0.

## Concepts
- macOS Keychain
- security find-generic-password
- OpenWarp
- API authentication
- HTTP 401
- INVALID_TOKEN
- byop-diag logging
- request logging

## Files
- `/Users/davec/Library/Logs/openwarp.log`

_Importance: 6 · Confidence: 1_
