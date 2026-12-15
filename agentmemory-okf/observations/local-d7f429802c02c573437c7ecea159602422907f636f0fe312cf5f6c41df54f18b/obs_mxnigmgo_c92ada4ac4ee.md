---
type: Observation
title: Created secret-hygiene skill
description: Adding devops procedure for credential rotation and redaction
resource: agentmemory://observation/obs_mxnigmgo_c92ada4ac4ee
tags: ["secret hygiene", "credential rotation", "credential redaction", "devops", "security best practices", "observation"]
timestamp: 2026-12-14T16:52:37.944749+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 7
confidence: 1
---
# Summary

A new devops skill 'secret-hygiene' was created to guide the agent through secure credential rotation. This ensures that when a leak is detected, the agent follows a strict protocol of enumeration, redaction, and source revocation rather than just editing local files.

## Facts
- Skill 'secret-hygiene' defines a standard procedure for handling leaked credentials.
- Procedure emphasizes: Never print secrets, enumerate all possible locations (backups, keychains, env files), classify hits vs fixtures, and revoke at source.
- Includes specific technical warnings: Avoid recursive grep on large dirs like ~/.hermes, use ripgrep (search_files) with file_glob='*' to catch .env files, and use Python for safe multi-line deletion instead of sed -i.
- Tool output noted missing metadata (version, author, license) in the skill frontmatter.

## Concepts
- secret hygiene
- credential rotation
- credential redaction
- devops
- security best practices

_Importance: 7 · Confidence: 1_
