---
type: CommandRun
title: Search email envelopes via Himalaya
description: Running terminal command to list recent emails
resource: agentmemory://observation/obs_mxoy7ne3_c67313fb5622
tags: ["email envelope search", "CLI email client", "himalaya", "commandrun"]
timestamp: 2026-12-15T17:01:19.275506+00:00
source: agentmemory
session_id: local-28bb0776abd25da26cd03d390ee293ed37003f9c5ef6f50b3e5cba3a178b5757
importance: 3
confidence: 1
---
# Summary

The user executed a Himalaya command to search for email envelopes received after 2026-12-14. The output provides a JSON list of recent messages, including subjects, senders, and message IDs.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account default --page-size 50 --json "after 2026-12-14"
- Found multiple envelopes including news from Houston Chronicle, Thangs, Ground News, and notifications from USAA
- Target email address: davec@mac.com

## Concepts
- email envelope search
- CLI email client
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
