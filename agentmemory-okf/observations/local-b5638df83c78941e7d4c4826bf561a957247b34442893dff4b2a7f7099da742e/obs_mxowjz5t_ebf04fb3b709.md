---
type: discovery
title: Skill Discovery: secret-hygiene
description: Retrieving capabilities for credential management and rotation
resource: agentmemory://observation/obs_mxowjz5t_ebf04fb3b709
tags: ["secret hygiene", "credential rotation", "secret redaction", "Git ownship verification", "entropy scanning", "discovery"]
timestamp: 2026-12-15T16:14:55.169156+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 7
confidence: 1
---
# Summary

The agent queried the skill database for 'secret-hygiene' to understand the standardized protocol for handling leaked credentials. This ensures that any subsequent secret management tasks follow strict security practices like redaction, multi-location enumeration, and source revocation.

## Facts
- The 'secret-hygiene' skill is used for removing or rotating leaked credentials.
- Procedure includes: redacting (never printing) secrets, enumerating all file types (.env, backups, snapshots), classifying hits, and verifying with ripgrep.
- Emphasizes that editing files is insufficient; revocation at the source (e.g., BotFather, provider console) is mandatory.
- Includes specific triage steps for GitGuardian/GitHub secret scanning alerts, such as checking commit history and verifying if the secret is in the local ancestor history.
- Provides regex patterns and command examples for redaction and enumeration (e.g., `security find-generic-password`).

## Concepts
- secret hygiene
- credential rotation
- secret redaction
- Git ownship verification
- entropy scanning

## Files
- `.env`

_Importance: 7 · Confidence: 1_
