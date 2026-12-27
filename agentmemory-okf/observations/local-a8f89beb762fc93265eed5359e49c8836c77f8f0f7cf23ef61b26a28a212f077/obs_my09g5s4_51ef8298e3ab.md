---
type: CommandRun
title: Himalaya INBOX envelope listing completed
description: Terminal command listed recent default-account INBOX mail via himalaya
resource: agentmemory://observation/obs_my09g5s4_51ef8298e3ab
tags: ["himalaya CLI", "email inbox listing", "terminal command", "mail envelope metadata", "commandrun"]
timestamp: 2026-12-23T15:01:20.068943+00:00
source: agentmemory
session_id: local-a8f89beb762fc93265eed5359e49c8836c77f8f0f7cf23ef61b26a28a212f077
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to enumerate recent messages from the default account INBOX and filtered the result through tail -28. The command succeeded and returned email metadata, but the captured output ended partway through ID 369975. This provides recent inbox message identifiers and subjects for later triage or reading.

## Facts
- Executed a terminal command with duration 1223 ms and status ok; no error was reported.
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m INBOX -s 25 -p 4 2>&1 | tail -28.
- Task id cron:4146a8cc1cca:369eddc338594a8cb102e07ff69439fd and tool call id call_702471516bfdebcb7bd6b3e2.
- Output is a table of recent INBOX messages with columns ID, FLAGS, SUBJECT, FROM, DATE, and SIZE.
- Most recent visible message ID 369991 is from TurboTax, dated 2026-12-22 19:21+00:00, size 104.64 KiB, subject about recent tax law changes.
- Other visible recent entries include ID 369990 from Kickstargogo titled A set of titanium kitchen tools at 71.63 KiB, ID 369989 from The Movie Database (TMDB) titled Welcome to TMDB at 20.50 KiB, ID 369988 from Trending Kickstarters titled A set of titanium kitchen tools at 71.78 KiB, and ID 369987 from Brian Roemmele titled A Christmas Card From Nikola Tesla at 54.89 KiB.
- The captured output was truncated while listing message ID 369975 from AAA Insurance about an affordable life insurance offer dated 2026-12-22 08:27-08:00.

## Concepts
- himalaya CLI
- email inbox listing
- terminal command
- mail envelope metadata

_Importance: 2 · Confidence: 1_
