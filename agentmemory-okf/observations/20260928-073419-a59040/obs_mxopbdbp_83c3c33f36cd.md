---
type: discovery
title: Skill Discovery: secret-hygiene
description: Retrieved documentation for the secret-hygiene skill
resource: agentmemory://observation/obs_mxopbdbp_83c3c33f36cd
tags: ["secret hygiene", "credential rotation", "secret scanning", "redaction", "dotenv", "discovery"]
timestamp: 2026-12-15T12:52:16.309764+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The agent queried the 'skill_view' tool to understand the 'secret-hygiene' skill. This provides a structured procedure for handling credential leaks, including enumeration, classification, and revocation steps.

## Facts
- The skill 'secret-hygiene' is used for removing or rotating leaked credentials.
- Procedures include enumeration of all config/env files, classification of hits, and scripted removal.
- Emphasizes redaction over printing and emphasizes revocation at the source as the only way to truly invalidate a secret.
- Includes specific guidance for triaging secret-scanner alerts (GitGuardian, GitHub).
- Provides regex examples for redaction and commands for checking git history and environment variables.

## Concepts
- secret hygiene
- credential rotation
- secret scanning
- redaction
- dotenv

## Files
- `none`

_Importance: 5 · Confidence: 1_
