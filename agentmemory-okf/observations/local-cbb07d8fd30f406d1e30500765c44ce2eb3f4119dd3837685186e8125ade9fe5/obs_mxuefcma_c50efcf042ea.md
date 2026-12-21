---
type: FileRead
title: Read amazon_access/secrets.py keychain secret storage module
description: post_tool_call hook output for read_file on secrets.py
resource: agentmemory://observation/obs_mxuefcma_c50efcf042ea
tags: ["Keychain secret storage", "Secret management", "Amazon integration", "OS secret store", "fileread"]
timestamp: 2026-12-19T12:34:03.298721+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 3
confidence: 1
---
# Summary

Read the secrets.py module defining keychain-backed secret storage for the Amazon integration. It establishes a closed SecretName enum, custom exception hierarchy, injectable runner for subprocess calls, and a SecretBackend protocol for macOS Keychain/Secret Service/mock backends. This reveals the security architecture for storing session cookies, HMAC keys, audit chain keys, and optional TOTP seeds outside the repo.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/src/amazon_access/secrets.py
- Tool: read_file, status: ok, duration: 131ms, no error
- SERVICE constant = "hermes-amazon" shared by all keychain items
- SecretName enum members: SESSION_COOKIES, SESSION_META, CONFIRM_HMAC_KEY, AUDIT_CHAIN_KEY, OTP_TOTP_SEED
- Exception classes: SecretError, SecretNotFound, BackendUnavailable, UnknownSecret
- Runner protocol injects subprocess calls; SecretBackend protocol supports macOS Keychain, Secret Service, or mock
- Policy: secrets live in OS secret store only, never in files/env/logs/repo; values are opaque strings

## Concepts
- Keychain secret storage
- Secret management
- Amazon integration
- OS secret store

## Files
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/src/amazon_access/secrets.py`

_Importance: 3 · Confidence: 1_
