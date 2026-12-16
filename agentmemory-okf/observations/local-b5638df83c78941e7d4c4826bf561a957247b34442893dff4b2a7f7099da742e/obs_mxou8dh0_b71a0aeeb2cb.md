---
type: CommandRun
title: Scan files for leaked Hugging Face tokens
description: Searching sensitive files for credentials discovered in /tmp/hf-leaked.tokens
resource: agentmemory://observation/obs_mxou8dh0_b71a0aeeb2cb
tags: ["credential leakage", "secret scanning", "environment variables", "token exposure", "commandrun"]
timestamp: 2026-12-15T15:09:54.612198+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 8
confidence: 1
---
# Summary

The agent executed a Python script to cross-reference leaked Hugging Face tokens against various local configuration and template files. This confirmed that sensitive credentials (HF_TOKEN) are present in multiple environment files and documentation templates across the Hermes directory structure.

## Facts
- HF_TOKEN leaks identified in multiple .env files
- Tokens found in /Users/davec/.hermes/.env and other profile-specific .env files
- Tokens also found in osascript-templates.md and binary blobs
- A user comment in .hermes_history suggests masking should only apply to upstream repos

## Concepts
- credential leakage
- secret scanning
- environment variables
- token exposure

## Files
- `/tmp/hf-leaked.tokens`
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/profiles/free/.env`
- `/Users/davec/.hermes/skills/apple/apple-notes/references/osascript-templates.md`
- `/Users/davec/.hermes/.hermes_history`

_Importance: 8 · Confidence: 1_
