---
type: FileRead
title: Read session.py for Amazon session persistence
description: Inspected the first 200 lines of the amazon-access session persistence module.
resource: agentmemory://observation/obs_my1gld8c_a2dcd666263d
tags: ["Python session persistence", "KeychainSecretStore", "cookie jar", "schema versioning", "Amazon cookies", "dataclasses", "exception hierarchy", "fileread"]
timestamp: 2026-12-24T11:09:06.492501+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

A terminal command displayed the first 200 lines of session.py, the module that persists Amazon login sessions with a cookie jar and metadata in a secret store. The code defines schema and timestamp handling, Amazon cookie detection, and session error types. This establishes the session persistence contract used by the rest of the tool.

## Facts
- The module implements Amazon session persistence using a cookie jar and metadata in the secret store.
- The design states the browser never keeps a profile on disk after login, so the keychain entry written here is the only durable session state.
- SCHEMA_VERSION is 1 and DEFAULT_VERIFY_TTL is a timedelta of 12 hours.
- The module defines SessionError and subclasses SessionNotFound, SessionCorrupt, and NoUsableCookies.
- SessionMeta is a frozen dataclass with schema_version, region, saved_at, last_verified_at, verify_after, user_agent, account_hint, and cookie_names.
- SessionMeta.to_dict serializes those fields, while from_dict validates the payload and raises SessionCorrupt on malformed input; the displayed output was truncated inside that method.
- utcnow returns a timezone-aware UTC datetime, and _iso and _parse handle ISO timestamps.
- is_amazon_cookie strips leading dots from the cookie domain and matches an Amazon domain regex covering domains such as amazon.com, amazon.co.uk, amazon.de, and amazon.co.jp.

## Concepts
- Python session persistence
- KeychainSecretStore
- cookie jar
- schema versioning
- Amazon cookies
- dataclasses
- exception hierarchy

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/session.py`

_Importance: 3 · Confidence: 1_
