---
type: CommandRun
title: Search for sensitive pattern in ~/.hermes
description: Regex search for credentials/tokens in environment files and tests
resource: agentmemory://observation/obs_mxnhuk9c_d707999a1a8e
tags: ["credential scanning", "regex search", "secret redaction", "environment variables", "commandrun"]
timestamp: 2026-12-14T16:35:28.656598+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 5
confidence: 1
---
# Summary

The user executed a recursive grep search within the ~/.hermes directory to identify files containing a specific sensitive credential pattern. Multiple .env files and test scripts (e.g., test_telegram_error_redaction.py) were flagged as potential locations for these strings.

## Facts
- Command used grep to search for the pattern '[0-9]{8,10}:AA[A-Za-z0-9_-]{30,}'
- Found matches in various .env files, .env backups, and test files
- Excluded directories: installs, _retired, browser-profile, cache, models

## Concepts
- credential scanning
- regex search
- secret redaction
- environment variables

## Files
- `~/.hermes/.env`
- `~/.hermes/hermes-agent/tests/gateway/test_telegram_error_redaction.py`
- `~/.hermes/hermes-agent/tests/gateway/test_weak_credential_guard.py`
- `~/.hermes/profiles/designer/.env`
- `~/.hermes/profiles/cc/.env`

_Importance: 5 · Confidence: 1_
