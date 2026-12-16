---
type: CommandRun
title: Search Himalaya envelopes
description: Listing recent emails using the Himalaya CLI
resource: agentmemory://observation/obs_mxouzrgb_bf96dfc56a87
tags: ["CLI email client", "himalaya envelope", "security alerts", "commandrun"]
timestamp: 2026-12-15T15:31:12.443329+00:00
source: agentmemory
session_id: local-597d98abdc7005242c82ccc21efe030e7911633e6eb0880b2c21d09426525a90
importance: 3
confidence: 1
---
# Summary

The user executed a search for email envelopes via the Himalaya CLI for messages received after 2026-12-14. This provides a snapshot of recent communications, including critical security alerts regarding secrets and expired tokens.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --page-size 50 "after 2026-12-14"
- Results include security alerts from GitGuardian (Secret detected in tgunr/agentmemory) and Hugging Face (token expired)
- Results also include financial notifications from USAA and various newsletters

## Concepts
- CLI email client
- himalaya envelope
- security alerts

_Importance: 3 · Confidence: 1_
