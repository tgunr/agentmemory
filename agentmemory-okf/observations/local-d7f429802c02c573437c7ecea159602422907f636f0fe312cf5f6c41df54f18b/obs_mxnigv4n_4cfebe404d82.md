---
type: discovery
title: Skill Discovery: secret-hygiene
description: View details of the secret-hygiene DevOps skill
resource: agentmemory://observation/obs_mxnigv4n_4cfebe404d82
tags: ["secret hygiene", "credential rotation", "credential revocation", "redaction", "DevOps", "discovery"]
timestamp: 2026-12-14T16:52:49.175265+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 5
confidence: 1
---
# Summary

The agent retrieved the definition and procedure for the 'secret-hygiene' skill. This skill provides a structured workflow for managing leaked credentials, emphasizing revocation over simple file editing.

## Facts
- Skill name: secret-hygiene
- Purpose: Procedure for removing or rotating leaked credentials.
- Core procedure: Redact matches (don't print), enumerate all possible locations (.env, backups, keychain, env vars), classify hits, and revoke at the source.
- Key tool recommendations: Use ripgrep (search_files) over recursive grep; use Python loops instead of sed -i for bulk removal.
- Pitfalls: Avoid recursive grep on large directories like ~/.hermes; be aware that search_files might skip hidden/gitignored files.

## Concepts
- secret hygiene
- credential rotation
- credential revocation
- redaction
- DevOps

## Files
- `devops/secret-hygiene/SKILL.md`

_Importance: 5 · Confidence: 1_
