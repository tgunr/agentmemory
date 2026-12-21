---
type: CommandRun
title: Probe macOS login keychain read/write access via security CLI
description: Verified keychain add/find/delete round-trip for service hermes-amazon-probe
resource: agentmemory://observation/obs_mxuutf3n_dea14f104cf4
tags: ["macOS Keychain", "security CLI", "credential storage", "keychain access probe", "add-generic-password / find-generic-password", "non-interactive keychain access", "commandrun"]
timestamp: 2026-12-19T20:12:53.555311+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

The agent probed the macOS login keychain to confirm it is accessible non-interactively: add, retrieve, and delete of a generic password entry under the service name hermes-amazon-probe all succeeded with exit code 0. This establishes that credential storage/retrieval for the Hermes-Amazon integration works without a keychain timeout or unlock prompt, and the temporary test item was removed afterward.

## Facts
- security show-keychain-info ~/Library/Keychains/login.keychain-db reports "no-timeout"; info_rc=0
- security add-generic-password -U -s hermes-amazon-probe -a probe succeeded; add_rc=0
- security find-generic-password -s hermes-amazon-probe -w returned the stored probe value; get_rc=0
- security delete-generic-password -s hermes-amazon-probe succeeded and cleaned up the test entry; del_rc=0
- Overall command exit_code=0, no errors; keychain access is unlocked and writable without timeout prompt
- Ran on device "user" as /Users/davec (login.keychain-db path)

## Concepts
- macOS Keychain
- security CLI
- credential storage
- keychain access probe
- add-generic-password / find-generic-password
- non-interactive keychain access

## Files
- `~/Library/Keychains/login.keychain-db`

_Importance: 5 · Confidence: 1_
