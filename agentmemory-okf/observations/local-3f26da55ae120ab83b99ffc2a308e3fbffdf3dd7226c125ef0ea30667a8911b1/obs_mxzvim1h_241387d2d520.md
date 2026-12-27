---
type: CommandRun
title: Himalaya envelope search query parse failure
description: Attempted to search INBOX for subject Sanoid with limit 20
resource: agentmemory://observation/obs_mxzvim1h_241387d2d520
tags: ["Himalaya mail CLI", "envelope search", "email search query syntax", "shell pipeline exit status", "commandrun"]
timestamp: 2026-12-23T08:31:19.829600+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 2
confidence: 1
---
# Summary

A cron-triggered terminal call tried to find an email with subject Sanoid in the default account INBOX using Himalaya's envelope search. Himalaya rejected the combined query syntax, and piping through head masked the nonzero command failure by reporting exit code 0. This matters because the search result was unavailable and the command needs corrected query/option placement.

## Facts
- Ran terminal command: /opt/homebrew/bin/himalaya envelope search --account default -m INBOX "SUBJECT \"Sanoid\"" -s 20 2>&1 | head -30
- Himalaya returned a parse error for query `SUBJECT "Sanoid" -s 20`, saying it expected filters such as not, date, after, from, to, subject, body, flag, or a nested filter.
- The tool reported exit_code 0 because the pipeline ended with head, even though the Himalaya command produced an error; stderr was captured by 2>&1.
- The error suggested running with --log-level to enable more verbose logs.

## Concepts
- Himalaya mail CLI
- envelope search
- email search query syntax
- shell pipeline exit status

_Importance: 2 · Confidence: 1_
