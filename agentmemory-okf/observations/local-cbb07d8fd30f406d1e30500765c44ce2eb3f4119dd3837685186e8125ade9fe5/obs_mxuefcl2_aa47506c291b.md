---
type: FileRead
title: Read amazon_access/session.py session persistence module
description: Post-tool-call hook output showing successful file read (81ms)
resource: agentmemory://observation/obs_mxuefcl2_aa47506c291b
tags: ["session persistence", "keychain secret store", "Amazon cookies", "Python dataclass", "fileread"]
timestamp: 2026-12-19T12:34:03.254158+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 3
confidence: 1
---
# Summary

A read_file tool call successfully retrieved the contents of session.py, which defines the Amazon session persistence layer. The module stores only keychain-backed session metadata and cookie names rather than browser profiles, with a frozen SessionMeta dataclass and an exception hierarchy for session store failures. This is the core session management code for the amazon-access package.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/src/amazon_access/session.py
- Tool: read_file, status ok, duration_ms 81, no error
- Module implements Amazon session persistence using keychain/secret store; no browser profile kept on disk after login
- Defines SessionError hierarchy: SessionNotFound, SessionCorrupt, NoUsableCookies
- SessionMeta dataclass stores schema_version, region, saved_at, last_verified_at, verify_after, user_agent, account_hint, cookie_names
- SCHEMA_VERSION = 1, DEFAULT_VERIFY_TTL = timedelta(hours=12)
- _AMAZON_DOMAIN_RE matches amazon.com, amazon.co.uk, amazon.de, amazon.co.jp, etc.
- is_amazon_cookie(cookie) filters cookies by Amazon domain
- Imports from .secrets: KeychainSecretStore, SecretName

## Concepts
- session persistence
- keychain secret store
- Amazon cookies
- Python dataclass

## Files
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/src/amazon_access/session.py`

_Importance: 3 · Confidence: 1_
