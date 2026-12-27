---
type: CommandRun
title: Himalaya email search query parse error
description: Terminal command to list recent Gmail envelopes failed in himalaya query parsing
resource: agentmemory://observation/obs_my1f7fwm_9da1a6409b2c
tags: ["Himalaya CLI", "email envelope search", "CLI query parsing", "pipe exit status masking", "commandrun"]
timestamp: 2026-12-24T10:30:17.158766+00:00
source: agentmemory
session_id: local-693508d7b92c95c874e956fb1a053e9fe1a907a902fe33277fc49a76f523e3a3
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to search Gmail envelopes with Himalaya after 2026-12-22 in descending date order. The search query was rejected because the page-size option was placed inside the query string, preventing a valid email list. This matters because the command needs corrected CLI syntax or option placement to retrieve the intended messages.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail after 2026-12-22 order by date desc --page-size 60 2>&1 | tail -60
- Himalaya returned: cannot parse search emails query `date desc --page-size 60`
- Parser pointed to position 11, found '-' and expected a space between sorters such as date, from, to, or subject
- The shell pipeline reported exit_code 0 and tool status ok because tail was the last command, masking the himalaya failure

## Concepts
- Himalaya CLI
- email envelope search
- CLI query parsing
- pipe exit status masking

_Importance: 2 · Confidence: 1_
