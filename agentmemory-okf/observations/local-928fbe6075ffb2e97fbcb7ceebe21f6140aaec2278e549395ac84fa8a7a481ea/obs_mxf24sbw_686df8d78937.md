---
type: FileRead
title: Read vault.py CLI command registration
description: Lines 230-295 of /Users/davec/.hermes/hermes-agent/hermes_cli/vault.py
resource: agentmemory://observation/obs_mxf24sbw_686df8d78937
tags: ["CLI argparse subparsers", "vault key storage migration", "keychain integration", "VaultError handling", "fileread"]
timestamp: 2026-12-08T18:53:22.412178+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 4
confidence: 1
---
# Summary

The agent read lines 230-295 of vault.py, revealing the CLI command structure for the hermes vault feature. The file defines subcommands for managing vault items (add, list, rm), detecting password manager sources, and managing key storage location including migration between OS keychain and vault.key file. The vault_command handler dispatches to subcommand handlers and surfaces VaultError messages through the console.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/vault.py, offset 230, limit 80, total_lines 295, file_size 12700
- _set_key_storage(value) updates config vault.key_storage and saves config
- register_cli() builds argparse tree for `hermes vault` with subcommands: add, list, rm, sources, key, key migrate
- `vault key migrate --to keychain|file` moves the vault key between OS keychain and vault.key with verification before removing the old copy
- vault_command() dispatches to _vault_handler and catches VaultError, printing red error messages
- keychain availability is checked via available("keychain") with ensure_import fallback and InstallError handling

## Concepts
- CLI argparse subparsers
- vault key storage migration
- keychain integration
- VaultError handling

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/vault.py`

_Importance: 4 · Confidence: 1_
