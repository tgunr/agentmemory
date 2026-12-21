---
type: file_write
title: Amazon session persistence module written to secret store
description: Post-tool-call output for content write operation
resource: agentmemory://observation/obs_mxue8fxx_2aa9ca1969e5
tags: ["session persistence", "keychain secret store", "Amazon cookie domain matching", "session metadata schema versioning", "file_write"]
timestamp: 2026-12-19T12:28:41.013112+00:00
source: agentmemory
session_id: local-b9b17ad804bc7de3cea1c296259f6374a67493d1823e2497d51f28c924347c60
importance: 7
confidence: 1
---
# Summary

A Python module for Amazon session persistence was written. It stores cookie jars and metadata in a keychain-backed secret store rather than on-disk browser profiles, with schema versioning, TTL-based verification, and Amazon domain filtering for cookies.

## Facts
- Module persists Amazon session cookies and metadata via KeychainSecretStore
- SCHEMA_VERSION is 1; DEFAULT_VERIFY_TTL is timedelta(hours=12)
- Amazon domain regex matches amazon.com, amazon.co.uk, amazon.de, amazon.co.jp and similar TLDs
- Classes defined: SessionError, SessionNotFound, SessionCorrupt, NoUsableCookies, SessionMeta, SessionRecord, SessionStore
- SessionMeta is a frozen dataclass with schema_version, region, saved_at, last_verified_at, verify_after, user_agent, account_hint, cookie_names
- SessionRecord.cookie_header() produces a single Cookie header string for non-browser HTTP probes
- No durable browser profile is kept on disk after login; only keychain entry persists session state

## Concepts
- session persistence
- keychain secret store
- Amazon cookie domain matching
- session metadata schema versioning

_Importance: 7 · Confidence: 1_
