---
type: CommandRun
title: Inspect amazon-access session and login code
description: Read session.py lines 200-320 and login.py lines 1-200
resource: agentmemory://observation/obs_my1glgje_a3ce203146dc
tags: ["Amazon session management", "cookie sanitization and deduplication", "schema validation", "OS secret store", "headed browser MFA login", "Python", "commandrun"]
timestamp: 2026-12-24T11:09:10.778228+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 4
confidence: 1
---
# Summary

The agent inspected the amazon-access session persistence and one-time login implementation. The code shows strict session validation, secret-store-backed cookie storage, liveness-based reverification, and an interactive browser login designed to keep credentials from the agent.

## Facts
- Command used sed to read ~/.hermes/amazon-access-src/amazon-access/src/amazon_access/session.py lines 200-320 and login.py lines 1-200.
- session.py raises SessionNotFound when no stored Amazon session exists and SessionCorrupt for invalid JSON, schema mismatch, or an empty cookie jar; SessionRecord stores cookies and metadata.
- needs_verification returns true when the current time is at or after meta.verify_after, or if session loading or validation fails.
- invalidate deletes the SESSION_COOKIES and SESSION_META secret entries; the reason is used for audit only and is not stored.
- _sanitize filters to Amazon cookies, deduplicates by name, domain, and path, preserves name, value, domain, path, expires, httpOnly, secure, and sameSite, and raises NoUsableCookies if no Amazon cookies remain.
- login.py describes a one-time interactive sign-in in a real headed browser where the agent does not see the password or OTP, detects signed-in state, copies amazon.* cookies into the OS secret store, and deletes the throwaway browser.

## Concepts
- Amazon session management
- cookie sanitization and deduplication
- schema validation
- OS secret store
- headed browser MFA login
- Python

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/session.py`
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/login.py`

_Importance: 4 · Confidence: 1_
