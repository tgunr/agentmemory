---
type: CommandRun
title: Check hermes-amazon keychain account and ~/.hermes/amazon-access contents
description: Successful terminal inspection of keychain metadata and access directory
resource: agentmemory://observation/obs_mxuvjr9x_63c3d9a1ba84
tags: ["macOS keychain lookup", "security find-generic-password", "HMAC key", "credential storage", "lock file", "hermes-amazon integration", "commandrun"]
timestamp: 2026-12-19T20:33:22.389501+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

The agent inspected the macOS keychain entry for service hermes-amazon to confirm its account label, finding it is set up for an HMAC key ("confirm.hmac_key"), and listed ~/.hermes/amazon-access/ showing a config.toml and an empty run.lock file. This suggests the Amazon access integration stores its HMAC secret in the system keychain and keeps local config plus a lock file in the home directory. No credential values were exposed.

## Facts
- Command: security find-generic-password -s hermes-amazon 2>&1 | grep '"acct"' ; echo "---"; ls -la ~/.hermes/amazon-access/
- Keychain service "hermes-amazon" has account label "confirm.hmac_key" (metadata only; no secret value retrieved)
- ~/.hermes/amazon-access/ contains config.toml (795 bytes, mode 600) and run.lock (0 bytes, mode 600)
- Directory ~/.hermes/amazon-access is mode drwxr-xr-x, owned by davec, modified Dec 19 14:33
- Exit code 0, no errors, duration 59ms

## Concepts
- macOS keychain lookup
- security find-generic-password
- HMAC key
- credential storage
- lock file
- hermes-amazon integration

## Files
- `~/.hermes/amazon-access/config.toml`
- `~/.hermes/amazon-access/run.lock`

_Importance: 4 · Confidence: 1_
