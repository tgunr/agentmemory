---
type: CommandRun
title: Search email envelopes via Himalaya
description: Executing terminal command to list recent email envelopes
resource: agentmemory://observation/obs_mxoqrgz4_719c7e016ac1
tags: ["email client CLI", "himalaya", "envelope search", "commandrun"]
timestamp: 2026-12-15T13:32:47.152411+00:00
source: agentmemory
session_id: local-84b5491a38987ee7a7c1ac8440ec3864bdcf54f0a0893fc2f0171a03e7f5e0bf
importance: 3
confidence: 1
---
# Summary

The user ran a terminal command using the Himalaya CLI to search for email envelopes received after 2026-12-13. The command returned a JSON list of recent email metadata for the default account.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account default --page-size 50 --json "after 2026-12-13"
- Found multiple envelopes including messages from Vinay Prasad, Nous Research, Conservative Free Press, and History Facts
- Results include message IDs, subjects, senders, and timestamps

## Concepts
- email client CLI
- himalaya
- envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
