---
type: file_write
title: Create Amazon session seeding script
description: Writes /tmp/amazon_seed_session.py to seed an Amazon session from Chrome cookies into the macOS keychain
resource: agentmemory://observation/obs_my1goir6_e827ea1dd446
tags: ["Chrome cookie extraction", "macOS keychain secrets", "Python session persistence", "Amazon Access", "file_write"]
timestamp: 2026-12-24T11:11:33.618642+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 4
confidence: 1
---
# Summary

The agent wrote a utility script to seed an Amazon Access session from freshly extracted Chrome cookies into the macOS keychain. The script includes validation before saving and verification after reload to confirm session persistence.

## Facts
- Created /tmp/amazon_seed_session.py with 1254 bytes, directories created, verified true, and lint status ok.
- Script reads a JSON cookies file from sys.argv[1] and sanity-checks that session-id is numeric and the at-main value length is greater than 100.
- Uses KeychainSecretStore with MacKeychainBackend and SessionStore to save cookies for region amazon.com with DEFAULT_USER_AGENT and account_hint None.
- After saving it prints the cookie count and verify_after, reloads the session, and checks that SESSION_COOKIES and SESSION_META secrets are present.

## Concepts
- Chrome cookie extraction
- macOS keychain secrets
- Python session persistence
- Amazon Access

## Files
- `/tmp/amazon_seed_session.py`

_Importance: 4 · Confidence: 1_
