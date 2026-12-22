---
type: file_write
title: amazon-access README skeleton written
description: Credential, session and purchasing guardrails for Amazon account access
resource: agentmemory://observation/obs_mxuebxu3_df3fbdc89d53
tags: ["secret storage", "session management", "macOS Keychain", "Linux Secret Service", "guardrails", "file_write"]
timestamp: 2026-12-19T12:31:24.171519+00:00
source: agentmemory
session_id: local-b9b17ad804bc7de3cea1c296259f6374a67493d1823e2497d51f28c924347c60
importance: 5
confidence: 1
---
# Summary

A README skeleton was created for the amazon-access workspace, documenting the design, secret-storage/session implementations, guardrail/failure-mode IDs, test instructions, and a macOS keychain smoke test. The file was written and verified successfully with no errors.

## Facts
- Wrote /home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/README.md (1537 bytes, dirs created, verified true)
- Documents DESIGN.md, src/amazon_access/secrets.py (SecretName registry, SecretBackend protocol, MacKeychainBackend/LinuxSecretServiceBackend, KeychainSecretStore) and src/amazon_access/session.py (SessionMeta/SessionRecord, SessionStore with save/load/sliding refresh/verification deadline/invalidate, amazon.*-only cookie filtering)
- Lists guardrail IDs GR-01 to GR-18 and failure modes FM-01 to FM-25
- Tests run via uv venv /tmp/amz-venv + pytest; no keychain, browser, network or Amazon account needed (mocked backend, injected CLI runner)
- Includes macOS security CLI smoke-test snippet using service name hermes-amazon
- Tool call status ok, no error, duration 102 ms

## Concepts
- secret storage
- session management
- macOS Keychain
- Linux Secret Service
- guardrails

## Files
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/README.md`

_Importance: 5 · Confidence: 1_
