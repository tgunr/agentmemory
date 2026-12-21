---
type: CommandRun
title: Stored Kilo gateway Bearer credentials in macOS Keychain
description: Terminal command added Bearer tokens for two Kilo API gateway URLs
resource: agentmemory://observation/obs_mwcm4l75_a1d8ea9ab52b
tags: ["macOS Keychain", "security add-internet-password", "Bearer authentication", "Kilo AI API gateway", "JWT", "commandrun"]
timestamp: 2026-11-11T21:10:04.599862+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 4
confidence: 1
---
# Summary

A terminal command extracted the Kilo API key from the environment file and stored it in macOS Keychain as a Bearer credential for two Kilo API gateway endpoints. Both keychain writes succeeded and were verified by lookup, intended to enable authenticated gateway access without printing the full key in the command output.

## Facts
- Ran from /Users/davec and read the KILOCODE_API_KEY value from /Users/davec/.hermes/.env; reported key length 311 without printing the full value.
- Used security add-internet-password to add a Bearer internet password for https://api.kilo.ai/api/gateway; exit code was 0.
- Used security add-internet-password to add a Bearer internet password for https://api.kilo.ai/api/gateway/v1; exit code was 0.
- Verification lookups returned account Bearer and server URLs for both keychain entries, with protocol type 0; creation/modification timestamps were 20261110030628Z for the first URL and 20261110052610Z for the second.

## Concepts
- macOS Keychain
- security add-internet-password
- Bearer authentication
- Kilo AI API gateway
- JWT

## Files
- `/Users/davec/.hermes/.env`

_Importance: 4 · Confidence: 1_
