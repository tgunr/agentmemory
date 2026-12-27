---
type: Search
title: Explored Hermes vault storage and encryption code
description: Grepped Hermes agent CLI and skills directories to map the vault feature
resource: agentmemory://observation/obs_mxym5wbc_6cc63a15ee99
tags: ["Hermes vault", "Fernet encryption", "TOTP/OTP", "keychain migration", "browser autofill field mapping", "skills integrations", "search"]
timestamp: 2026-12-22T11:21:43.896969+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

An investigation mapped how the Hermes vault feature stores and decrypts credentials. The core implementation lives in agent/vault_store.py with Fernet encryption and keychain/file migration, while the CLI commands.py grep was empty. This establishes where vault logic and skills integrations reside for later work.

## Facts
- Grep for 'vault' in ~/.hermes/hermes-agent/hermes_cli/commands.py returned no matches, so the CLI command is not defined there.
- ~/.hermes/hermes-agent/agent/vault_store.py defines VAULT_KINDS = ("login", "payment", "address") and browser autofill field maps such as address_line1 to address-line1.
- VaultStore encrypts vault.json.enc using Fernet; key handling includes _create_key, _write_key_file, _fernet, _key, and migration via migrate_key to _migrate_to_keychain or _migrate_to_file.
- Supporting helpers include normalize_otp_secret, totp_now with digits=6 and period=30, and IPv6 host normalization so saved and page-derived forms compare equal.
- ~/.hermes/skills/integrations/ lists amazon-access, api-access, google-business-profile, kilo-agentmemory-integration, and kilo-code (output truncated).

## Concepts
- Hermes vault
- Fernet encryption
- TOTP/OTP
- keychain migration
- browser autofill field mapping
- skills integrations

## Files
- `~/.hermes/hermes-agent/agent/vault_store.py`
- `~/.hermes/hermes-agent/hermes_cli/commands.py`
- `~/.hermes/skills/integrations/`

_Importance: 5 · Confidence: 1_
