---
type: FileRead
title: Read session.py with Amazon session persistence logic
description: Amazon access module reads session state from secret store
resource: agentmemory://observation/obs_mxued1hc_4edf080e0c50
tags: ["session persistence", "keychain secret store", "Amazon domain filtering", "session metadata dataclass", "fileread"]
timestamp: 2026-12-19T12:32:15.552774+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 4
confidence: 1
---
# Summary

The agent read session.py which implements Amazon session persistence using a keychain secret store. The module stores only cookie jar and metadata with no browser profile retained on disk after login. It defines schema versioning, a 12-hour verification TTL, Amazon domain cookie filtering, and custom exceptions for session store failures.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/src/amazon_access/session.py
- Tool: read_file, duration 36ms, status ok
- SessionMeta dataclass with schema_version=1, DEFAULT_VERIFY_TTL=12 hours
- Only keychain entry persists session state; no browser profile kept on disk after login
- Amazon domain regex matches amazon.com, .co.uk, .de, .co.jp and similar TLDs
- Custom exceptions: SessionError, SessionNotFound, SessionCorrupt, NoUsableCookies
- Module imports KeychainSecretStore and SecretName from .secrets

## Concepts
- session persistence
- keychain secret store
- Amazon domain filtering
- session metadata dataclass

## Files
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/src/amazon_access/session.py`

_Importance: 4 · Confidence: 1_
