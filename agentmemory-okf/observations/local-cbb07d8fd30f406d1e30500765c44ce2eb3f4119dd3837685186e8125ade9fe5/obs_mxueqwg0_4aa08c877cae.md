---
type: FileRead
title: amazon-access CLI entry point module
description: Python argparse-based CLI for Amazon checkout automation
resource: agentmemory://observation/obs_mxueqwg0_4aa08c877cae
tags: ["CLI entry point", "argparse subcommands", "HMAC key management", "audit hash chain", "OS secret store", "Amazon checkout automation", "fileread"]
timestamp: 2026-12-19T12:43:02.208908+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 5
confidence: 1
---
# Summary

Captured the CLI entry point for amazon-access, a Python tool that automates Amazon checkout using HMAC-signed confirmation tokens and an audit hash chain. The module exposes seven argparse subcommands, separating offline preview/replay from live confirm/place operations that require a browser session. Secrets are managed cross-platform through Mac Keychain or Linux Secret Service backends.

## Facts
- CLI tool named amazon-access with subcommands: init, preview, confirm, place, ledger, audit-verify, replay
- Offline commands work anywhere; live commands require Playwright plus a signed-in session
- HMAC keys (CONFIRM_HMAC_KEY, AUDIT_CHAIN_KEY) are created and stored in the OS secret store via KeychainSecretStore
- Secret backend: MacKeychainBackend on Darwin, LinuxSecretServiceBackend on other platforms
- AuditLog maintains a hash chain verifiable by the audit-verify command
- GuardedCheckout orchestrates page, config, secrets, ledger, audit, and RunLock
- OrderRequest takes asin, quantity, and shipping_option fields
- replay command performs offline dry run against saved checkout HTML

## Concepts
- CLI entry point
- argparse subcommands
- HMAC key management
- audit hash chain
- OS secret store
- Amazon checkout automation

## Files
- `amazon_access/cli.py`

_Importance: 5 · Confidence: 1_
