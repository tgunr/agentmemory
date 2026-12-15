---
type: FileRead
title: Read plex-support-watch.py
description: Inspecting the Plex support email monitoring script
resource: agentmemory://observation/obs_mxnmr65p_c557d0e0d753
tags: ["IMAP email monitoring", "state management via JSON", "environment variable credential retrieval", "Python automation", "fileread"]
timestamp: 2026-12-14T18:52:48.493820+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 4
confidence: 1
---
# Summary

The user is reading a Python script designed to monitor a Gmail account for specific Plex support notifications. The script manages state via a JSON cache of IMAP UIDs to avoid duplicate processing.

## Facts
- Script watches davec@carltontc.com for new Plex support replies via IMAP.
- State (seen UIDs) is stored in ~/.hermes/cache/plex-support-watch.json.
- Passwords are retrieved from GMAIL_APP_PW environment variable or extracted from ~/.config/himalaya/config.toml.
- Filter logic uses ALLOWED_SENDERS and IGNORE_SENDERS tuples.

## Concepts
- IMAP email monitoring
- state management via JSON
- environment variable credential retrieval
- Python automation

## Files
- `/Users/davec/.hermes/scripts/plex-support-watch.py`

_Importance: 4 · Confidence: 1_
