---
type: CommandRun
title: macOS keychain lookup for Kilo and OpenWarp credentials
description: Terminal keychain search for Kilo and warp-related credentials
resource: agentmemory://observation/obs_mucisb1p_fa875f569a6b
tags: ["macOS Keychain", "security CLI keychain lookup", "keychain dump-keychain", "MCP credentials", "API access token", "commandrun"]
timestamp: 2026-09-22T10:17:08.072381+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 6
confidence: 1
---
# Summary

A terminal keychain probe tried to retrieve Kilo credentials and any item labelled warp, but the targeted generic-password lookups failed. The keychain dump search revealed OpenWarp-related MCP credential entries plus an x-access-token entry for builder.kiloapps.io, indicating likely local storage locations for this integration.

## Facts
- The command attempted security find-generic-password -a "Kilo" and security find-generic-password -l "warp"; both searches reported the specified item could not be found in the keychain.
- A security dump-keychain search found three generic password items with service dev.openwarp.OpenWarp and accounts FileBasedMcpCredentials, TemplatableMcpCredentials, and AgentProviderSecrets.
- Those three keychain items are stored in /Users/davec/Library/Keychains/login.keychain-db.
- A separate internet password item for builder.kiloapps.io with account x-access-token was also found in the same login keychain.
- The output showed keychain metadata only and did not display credential values.

## Concepts
- macOS Keychain
- security CLI keychain lookup
- keychain dump-keychain
- MCP credentials
- API access token

## Files
- `/Users/davec/Library/Keychains/login.keychain-db`

_Importance: 6 · Confidence: 1_
