---
type: discovery
title: Skill discovery: secret-hygiene
description: Viewing documentation for credential rotation and removal procedure
resource: agentmemory://observation/obs_mxopdryh_f16aae6e0981
tags: ["secret hygiene", "credential rotation", "secret scanning", "redaction", "entropy analysis", "discovery"]
timestamp: 2026-12-15T12:54:08.585229+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'secret-hygiene' skill definition to understand the standard operating procedure for handling leaked credentials. This includes specific commands for redaction, enumeration of files, and triaging git history.

## Facts
- Skill name: secret-hygiene
- Covers enumeration, classification, removal, redaction, and revocation of leaked credentials.
- Emphasizes redaction during display and checking multiple locations (env, backups, keychain).
- Distinguishes between file editing and actual revocation at the source.
- Provides triage steps for secret-scanner alerts (GitGuardian, GitHub).

## Concepts
- secret hygiene
- credential rotation
- secret scanning
- redaction
- entropy analysis

## Files
- `.env`
- `.env.bak-*`

_Importance: 5 · Confidence: 1_
