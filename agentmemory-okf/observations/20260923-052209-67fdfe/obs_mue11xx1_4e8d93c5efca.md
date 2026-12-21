---
type: CommandRun
title: Bitwarden CLI renamed and status checked
description: Renamed local bw binary, then verified Homebrew bw version and authentication status
resource: agentmemory://observation/obs_mue11xx1_4e8d93c5efca
tags: ["Bitwarden CLI", "command-line authentication status", "commandrun"]
timestamp: 2026-09-23T11:36:16.882758+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 3
confidence: 1
---
# Summary

The user renamed the local Bitwarden CLI binary to bw-whois and refreshed the shell hash table. The system's bw resolved to the Homebrew installation at /opt/homebrew/bin/bw, version 2026.9.0. Running bw status showed the CLI is unauthenticated with no server configured, and it initialized the local data store.

## Facts
- Command moved /Users/davec/bin/bw to /Users/davec/bin/bw-whois and ran hash -r
- which bw resolved to /opt/homebrew/bin/bw, not the renamed local binary
- Bitwarden CLI version is 2026.9.0
- bw status reports status: unauthenticated, serverUrl: null, lastSync: null
- CLI created data directory /Users/davec/Library/Application Support/Bitwarden CLI and data.json

## Concepts
- Bitwarden CLI
- command-line authentication status

## Files
- `/Users/davec/bin/bw`
- `/Users/davec/bin/bw-whois`
- `/opt/homebrew/bin/bw`
- `/Users/davec/Library/Application Support/Bitwarden CLI/data.json`

_Importance: 3 · Confidence: 1_
