---
type: CommandRun
title: Failed himalaya email search due to invalid query syntax
description: Searching for Sanoid/Syncoid Monitoring emails via himalaya CLI
resource: agentmemory://observation/obs_my2gq8un_a6e9513dfabd
tags: ["himalaya CLI", "email search query syntax", "Sanoid/Syncoid monitoring", "commandrun"]
timestamp: 2026-12-25T04:00:40.271864+00:00
source: agentmemory
session_id: local-48d83b19bef60c38062dec5fcdf651d38a1f53965ef12a46fc39f4b24b5090f7
importance: 4
confidence: 1
---
# Summary

A terminal command was run to search emails with subject "Sanoid/Syncoid Monitoring" using himalaya's envelope search. The query failed because himalaya expects lowercase field names like subject and does not accept -s 10 within the query string. The command itself exited with code 0, but no results were returned due to the parse error.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope search --account default "SUBJECT \"Sanoid/Syncoid Monitoring\"" -s 10 2&>1 | head -20
- Himalaya rejected query because field names must be lowercase (subject, not SUBJECT)
- The -s 10 limit was placed inside the query string instead of as a CLI argument
- Tool exited with code 0 despite the query parse error
- Target emails relate to Sanoid/Syncoid monitoring (ZFS snapshot tools)

## Concepts
- himalaya CLI
- email search query syntax
- Sanoid/Syncoid monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
