---
type: Search
title: Search for Telegram Bot Token
description: Searching for credentials in .hermes directory
resource: agentmemory://observation/obs_mufnau3q_9b604525d49a
tags: ["credential leak", "sensitive data discovery", "hidden files", "TELEGRAM_BOT_TOKEN", "search"]
timestamp: 2026-09-24T14:46:49.571345+00:00
source: agentmemory
session_id: 20260924_094430_4009bb
importance: 5
confidence: 1
---
# Summary

A search for "TELEGRAM_BOT_TOKEN" within the .hermes directory yielded no visible results but identified a large number of matches in hidden, gitignored, or cached files. This suggests credentials or tokens are being logged or cached in the local hermes environment.

## Facts
- Pattern "TELEGRAM_BOT_TOKEN" found in 337 instances across 50 hidden or gitignored files.
- Matches found in /Users/davec/.hermes/bootstrap-cache/ scripts and /Users/davec/.hermes/pastes/ text files.
- Matches found in /Users/davec/.hermes/logs/errors.log.1.

## Concepts
- credential leak
- sensitive data discovery
- hidden files
- TELEGRAM_BOT_TOKEN

## Files
- `/Users/davec/.hermes/bootstrap-cache/install-b2150a36e17b38d84a718ac6cfa0ef66e5cf64b4.sh`
- `/Users/davec/.hermes/pastes/paste_1_115935.txt`
- `/Users/davec/.hermes/logs/errors.log.1`

_Importance: 5 · Confidence: 1_
