---
type: FileRead
title: Read amazon-access README.md
description: Post-tool call observation from read_file at /home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/README.md
resource: agentmemory://observation/obs_mxuefclf_3b668c392811
tags: ["secret management", "keychain", "session management", "Amazon access guardrails", "fileread"]
timestamp: 2026-12-19T12:34:03.267065+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 3
confidence: 1
---
# Summary

The agent read the README.md for the amazon-access skeleton project, which documents credential/session guardrails, secret storage backends (macOS Keychain and Linux Secret Service), session management, and test instructions. This establishes the project structure and key implementation files for Amazon account access guardrails.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/README.md
- Project: amazon-access (skeleton) - credential, session and purchasing guardrails for Amazon account access
- DESIGN.md covers threat model, secret inventory, Keychain commands, login/MFA, session lifecycle, guardrail IDs GR-01 to GR-18, failure modes FM-01 to FM-25
- src/amazon_access/secrets.py defines SecretName registry, SecretBackend protocol, MacKeychainBackend (/usr/bin/security), LinuxSecretServiceBackend (secret-tool), KeychainSecretStore
- src/amazon_access/session.py defines SessionMeta/SessionRecord and SessionStore with save, load, sliding refresh, verification deadline, invalidate, amazon.*-only cookie filtering
- Tests run via uv venv and pytest; no keychain, browser, network or Amazon account needed - backend is mocked
- File size: 1537 bytes, 36 lines, not truncated, not binary

## Concepts
- secret management
- keychain
- session management
- Amazon access guardrails

## Files
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/README.md`

_Importance: 3 · Confidence: 1_
