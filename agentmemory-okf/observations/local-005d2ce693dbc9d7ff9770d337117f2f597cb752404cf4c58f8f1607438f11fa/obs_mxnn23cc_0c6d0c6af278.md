---
type: CommandRun
title: Search email envelopes via Himalaya
description: Retrieving recent email metadata using CLI
resource: agentmemory://observation/obs_mxnn23cc_0c6d0c6af278
tags: ["IMAP email search", "CLI email client", "himalaya", "envelope search", "commandrun"]
timestamp: 2026-12-14T19:01:18.060178+00:00
source: agentmemory
session_id: local-005d2ce693dbc9d7ff9770d337117f2f597cb752404cf4c58f8f1607438f11fa
importance: 3
confidence: 1
---
# Summary

The user ran a Himalaya CLI command to search for email envelopes received after 2026-12-13. This provides a list of recent email metadata for further inspection or processing.

## Facts
- Command executed: himalaya --account default envelope search --json --page-size 50 after 2026-12-13
- Retrieved multiple email envelopes including subjects like "(1 new result) milling machine" and "Winter Icons: LOEWE & Prada..."
- Output includes message IDs, senders, recipients, dates, and sizes

## Concepts
- IMAP email search
- CLI email client
- himalaya
- envelope search

## Files
- `N/A`

_Importance: 3 · Confidence: 1_
