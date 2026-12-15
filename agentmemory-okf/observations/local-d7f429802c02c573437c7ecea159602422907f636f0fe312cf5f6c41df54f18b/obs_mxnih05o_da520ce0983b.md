---
type: file_edit
title: Update secret-hygiene skill documentation
description: Extending metadata and usage guidelines for the secret hygiene skill
resource: agentmemory://observation/obs_mxnih05o_da520ce0983b
tags: ["secret hygiene", "credential rotation", "dotfile-management", "security metadata", "file_edit"]
timestamp: 2026-12-14T16:52:55.692014+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 4
confidence: 1
---
# Summary

The 'secret-hygiene' skill definition was patched to provide more comprehensive metadata and clearer usage instructions. This ensures better discovery and context for when to invoke credential rotation or removal procedures.

## Facts
- Updated the 'secret-hygiene' skill metadata to include version 1.0.0, author 'hermess', and MIT license.
- Added tags: secrets, credentials, security, dotenv.
- Added related skills: dotfile-management, logging-management.
- Expanded 'When to Use' section to include token/API key removal, service retirement, and accidental credential pasting.

## Concepts
- secret hygiene
- credential rotation
- dotfile-management
- security metadata

_Importance: 4 · Confidence: 1_
