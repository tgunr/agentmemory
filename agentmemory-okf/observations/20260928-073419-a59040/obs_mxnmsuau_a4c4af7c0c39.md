---
type: discovery
title: Skill Discovery: secret-hygiene
description: Viewing details for the secret-hygiene skill
resource: agentmemory://observation/obs_mxnmsuau_a4c4af7c0c39
tags: ["secret management", "credential rotation", "secret redaction", "environment variable security", "discovery"]
timestamp: 2026-12-14T18:54:06.438388+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'secret-hygiene' skill. This skill provides a standardized procedure for handling credential leaks, including searching for copies in environment files, backups, and keychains, and ensuring secrets are revoked at the source.

## Facts
- The 'secret-hygiene' skill is used for removing or rotating leaked credentials.
- Procedure involves enumeration (env files, backups, keychain), classification, and scripted removal.
- Emphasizes redaction (never printing secrets) and revocation at the source as the only way to invalidate a secret.
- Identifies pitfalls such as `grep -r` hanging on large directories like `~/.hermes` and `search_files` skipping hidden files.

## Concepts
- secret management
- credential rotation
- secret redaction
- environment variable security

## Files
- `.env`

_Importance: 5 · Confidence: 1_
