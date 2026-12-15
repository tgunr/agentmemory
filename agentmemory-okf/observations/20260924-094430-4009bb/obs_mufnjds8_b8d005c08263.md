---
type: CommandRun
title: Remove TELEGRAM_BOT_TOKEN from multiple profile .env files
description: Cleaning up environment variables across hermes profiles
resource: agentmemory://observation/obs_mufnjds8_b8d005c08263
tags: ["environment variable cleanup", "sed in-place editing", "credential management", ".env files", "commandrun"]
timestamp: 2026-09-24T14:53:28.322762+00:00
source: agentmemory
session_id: 20260924_094430_4009bb
importance: 5
confidence: 1
---
# Summary

A shell script was executed to purge the TELEGRAM_BOT_TOKEN environment variable from various Hermes profile .env files to prevent credential leakage or centralization. The operation successfully updated multiple profiles and verified their contents.

## Facts
- The command targeted the TELEGRAM_BOT_TOKEN variable.
- The default profile .env file was missing (os error 2).
- Successfully removed the variable from ai, cc, ollama, ranch, shop, and ollama state-snapshot profiles using sed.
- Verification step confirms the variable is no longer present in the updated files.

## Concepts
- environment variable cleanup
- sed in-place editing
- credential management
- .env files

## Files
- `/Users/davec/.hermes/profiles/ai/.env`
- `/Users/davec/.hermes/profiles/cc/.env`
- `/Users/davec/.hermes/profiles/ollama/.env`
- `/Users/davec/.hermes/profiles/ranch/.env`
- `/Users/davec/.hermes/profiles/shop/.env`
- `/Users/davec/.hermes/profiles/ollama/state-snapshots/20260615-094159-pre-update/.env`

_Importance: 5 · Confidence: 1_
