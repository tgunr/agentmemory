---
type: discovery
title: Skill Discovery: secret-hygiene
description: Retrieved operational procedures for credential rotation and removal
resource: agentmemory://observation/obs_mxo7ynlq_2f9aa35e4e1b
tags: ["secret hygiene", "credential rotation", "redaction", "credential revocation", "ripgrep optimization", "discovery"]
timestamp: 2026-12-15T04:46:29.630899+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'secret-hygiene' skill. This skill outlines a rigorous multi-step process for identifying, redacting, and revoking credentials while avoiding common performance pitfalls like hanging on large directories or missing gitignored files.

## Facts
- The 'secret-hygiene' skill provides a protocol for removing or rotating leaked credentials.
- Procedures include: never printing the secret, enumerating all copies (live config, .env, backups, keychain), classifying hits, and revoking at the source.
- Technical pitfalls: avoid recursive grep on large directories, ensure hidden/.env files are included in searches, and distinguish between real secrets and documentation templates.
- Recommended tool usage: use ripgrep (search_files) with file_glob='*' instead of recursive os.walk or grep to avoid hangs and timeouts.

## Concepts
- secret hygiene
- credential rotation
- redaction
- credential revocation
- ripgrep optimization

## Files
- `.env`

_Importance: 5 · Confidence: 1_
