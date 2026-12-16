---
type: CommandRun
title: Search Himalaya email envelopes
description: Listing email envelopes since 2026-12-14
resource: agentmemory://observation/obs_mxou1ljr_0fa2b4d4f359
tags: ["CLI email client", "himalaya", "email envelope search", "security alerts", "commandrun"]
timestamp: 2026-12-15T15:04:38.487356+00:00
source: agentmemory
session_id: local-55e612faa1c5d77bb984dec9403ae4df998fc4ab58a227ce39269258d2c65b77
importance: 3
confidence: 1
---
# Summary

The user executed a search using the Himalaya CLI to list email envelopes from the last two days. This provides visibility into recent communications, including potential security alerts and financial notifications.

## Facts
- Used command: /opt/homebrew/bin/himalaya envelope search --account default after 2026-12-14
- Retrieved multiple email envelopes with IDs ranging from 368904 to 368927
- Identified security-related emails from GitGuardian (secret detected in tgunr/agentmemory) and Hugging Face (token expired)
- Identified financial notifications from USAA regarding deposits and DriveSafe activity

## Concepts
- CLI email client
- himalaya
- email envelope search
- security alerts

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
