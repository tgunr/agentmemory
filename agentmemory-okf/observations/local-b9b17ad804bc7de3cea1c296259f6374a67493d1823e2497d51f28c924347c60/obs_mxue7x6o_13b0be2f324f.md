---
type: FileRead
title: Keychain secret storage module for Amazon integration
description: Python source defining closed enum secret names and OS keychain backends
resource: agentmemory://observation/obs_mxue7x6o_13b0be2f324f
tags: ["keychain secret storage", "OS secret store", "closed enum secret names", "SecretBackend protocol", "macOS Keychain backend", "fileread"]
timestamp: 2026-12-19T12:28:16.704208+00:00
source: agentmemory
session_id: local-b9b17ad804bc7de3cea1c296259f6374a67493d1823e2497d51f28c924347c60
importance: 6
confidence: 1
---
# Summary

Observed Python source for a keychain-backed secret store used by the Amazon integration. It enforces a closed enum of secret names, wraps macOS keychain and Secret Service backends behind an injectable protocol, and ensures secrets never leak into exceptions, logs, or the repository.

## Facts
- Module provides keychain-backed secret storage for Amazon integration per DESIGN.md "Secret storage" policy
- SERVICE constant = "hermes-amazon"
- SecretName closed enum: SESSION_COOKIES, SESSION_META, CONFIRM_HMAC_KEY, AUDIT_CHAIN_KEY, OTP_TOTP_SEED
- Exceptions: SecretError, SecretNotFound, BackendUnavailable, UnknownSecret — never carry secret values
- SecretBackend protocol: get, set, delete, list_accounts (macOS Keychain, Secret Service, or mock)
- MacKeychainBackend parses security dump-generic-password output via _DUMP_SVCE_RE and _DUMP_ACCT_RE regexes
- default_runner uses subprocess.run with 30s timeout, raises BackendUnavailable on missing tool or timeout
- Policy: secrets live in OS secret store only; never in files, env files, logs, or repo; OTP_TOTP_SEED is opt-in safety reduction

## Concepts
- keychain secret storage
- OS secret store
- closed enum secret names
- SecretBackend protocol
- macOS Keychain backend

## Files
- `hermes_amazon/secrets.py`

_Importance: 6 · Confidence: 1_
