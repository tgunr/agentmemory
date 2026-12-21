---
type: Search
title: Inspect agent/vault_store.py encrypted vault paths and key handling
description: Grep of vault_store.py in /Users/davec/.hermes/hermes-agent for storage location and JSON/key logic
resource: agentmemory://observation/obs_mxf1v4qh_aba258430324
tags: ["encrypted vault", "vault.json.enc", "HERMES_HOME", "JSON payload schema", "file permissions 0600", "Python pathlib", "search"]
timestamp: 2026-12-08T18:45:51.929712+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 6
confidence: 1
---
# Summary

A grep of agent/vault_store.py revealed that the encrypted vault lives at <HERMES_HOME>/vault/vault.json.enc with a companion vault.key, and both CLI and TUI write to the same file. The inspection also surfaced key-loss error messages and the JSON payload schema (version 1, items), which is relevant for understanding vault backup and migration behavior.

## Facts
- The encrypted vault is profile-scoped under <HERMES_HOME>/vault/, with vault files created with 0600 permissions.
- VaultStore.__init__ defaults base_dir to Path(get_hermes_home()) / "vault" and sets _vault_path to that base / "vault.json.enc".
- Both the "hermes vault add" CLI and a TUI slash worker write the same vault.json.enc file.
- When the vault key is missing or invalid, vault.json.enc is left untouched; the error suggests copying vault.key next to vault.json.enc, restoring the keychain entry if deleted, or deleting vault.json.enc if saved items are expendable.
- VaultStore.own_copied_key(published_base: Path) returns Optional[dict] and handles copied-key validation.
- The stored JSON payload is {"version": 1, "items": items}, and loading uses json.loads(raw.decode("utf-8")).

## Concepts
- encrypted vault
- vault.json.enc
- HERMES_HOME
- JSON payload schema
- file permissions 0600
- Python pathlib

## Files
- `/Users/davec/.hermes/hermes-agent/agent/vault_store.py`

_Importance: 6 · Confidence: 1_
