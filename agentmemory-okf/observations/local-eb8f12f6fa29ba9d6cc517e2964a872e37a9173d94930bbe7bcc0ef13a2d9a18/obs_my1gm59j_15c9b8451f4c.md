---
type: CommandRun
title: Amazon access env check failed: keychain secrets missing and cryptography not installed
description: Terminal check of ~/.hermes/amazon-access and ~/.venvs/amazon-access exited 1
resource: agentmemory://observation/obs_my1gm59j_15c9b8451f4c
tags: ["macOS keychain lookup (security find-generic-password)", "Python virtualenv dependency check", "ModuleNotFoundError for cryptography", "playwright", "Amazon access automation", "commandrun"]
timestamp: 2026-12-24T11:09:42.823389+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 6
confidence: 1
---
# Summary

A diagnostic terminal command for the Amazon access setup found that neither macOS keychain credential set (session.cookies, session.meta) exists and the amazon-access virtualenv is missing the cryptography dependency, causing the command to exit 1. This blocks any automation relying on those credentials or crypto imports until secrets are stored in the keychain and the venv dependencies are installed.

## Facts
- macOS keychain lookups for service "hermes-amazon" with account "session.cookies" and "session.meta" both returned missing
- ~/.hermes/amazon-access/ contains config.toml (795 bytes, mode -rw-------, dated Dec 19 14:10) and run.lock (0 bytes, mode -rw-------, dated Dec 19 14:33)
- ~/.venvs/amazon-access/bin/python -c "import cryptography, playwright" raised ModuleNotFoundError: No module named 'cryptography' (playwright not reached)
- Command exited 1; was flagged for script execution via -e/-c and auto-approved by an earlier 'always' approval

## Concepts
- macOS keychain lookup (security find-generic-password)
- Python virtualenv dependency check
- ModuleNotFoundError for cryptography
- playwright
- Amazon access automation

## Files
- `~/.hermes/amazon-access/config.toml`
- `~/.hermes/amazon-access/run.lock`
- `~/.venvs/amazon-access/bin/python`

_Importance: 6 · Confidence: 1_
