---
type: file_edit
title: Update hermes-secrets skill documentation
description: Patching SKILL.md with credential discovery workflows
resource: agentmemory://observation/obs_mthh4gy9_95bf3eec0025
tags: ["credential discovery", "Apple Notes automation", "osascript", "environment variables", "macOS keychain", "file_edit"]
timestamp: 2026-08-31T16:49:44.909931+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

The documentation for the 'hermes-secrets' skill was updated to include a specific discovery order for finding API keys on a Mac. This includes instructions for querying Apple Notes via osascript and distinguishing between actual API keys and Electron cookie-encryption keys in the Keychain.

## Facts
- Apple Notes contains most API keys in notes named *_API_KEY
- Apple Notes can be accessed via osascript: `tell application "Notes" ... plaintext of n`
- Hermes manages credentials in ~/.hermes/.env and ~/.hermes/profiles/*/.env
- Keychain entries like "AbacusAI Safe Storage" are Electron cookie-encryption keys, not API keys
- Local reading of these sources is permitted per user preference on single-user Macs

## Concepts
- credential discovery
- Apple Notes automation
- osascript
- environment variables
- macOS keychain

## Files
- `hermes-secrets/SKILL.md`

_Importance: 5 · Confidence: 1_
