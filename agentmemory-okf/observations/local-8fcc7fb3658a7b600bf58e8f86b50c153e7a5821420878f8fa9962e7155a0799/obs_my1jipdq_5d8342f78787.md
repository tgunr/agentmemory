---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list for gmail account with sender/subject exclusion filter
resource: agentmemory://observation/obs_my1jipdq_5d8342f78787
tags: ["himalaya CLI", "email envelope listing", "grep exclusion filter", "Gmail IMAP", "commandrun"]
timestamp: 2026-12-24T12:31:01.118768+00:00
source: agentmemory
session_id: local-8fcc7fb3658a7b600bf58e8f86b50c153e7a5821420878f8fa9962e7155a0799
importance: 3
confidence: 1
---
# Summary

The terminal invoked the himalaya CLI to list recent Gmail message envelopes, applying a grep exclusion filter to remove known noisy mailing lists and senders. The filtered result contained one message from fduncanh about the Aquamacs 4.0 beta release, suggesting the inbox was otherwise clear after filtering. This is a routine email triage operation using a command-line IMAP client.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail -s 80 piped through grep -Ev to exclude Quora, MyMiniFactory, Ground News, Plex, Grok Bot, Nextdoor, and other noisy senders
- Command completed successfully with exit code 0 in 971 ms; no error returned
- Single email returned: ID 114973 from fduncanh, subject "Re: [aquamacs-devel] Aquamacs 4.0 beta is available", dated 2026-12-24 00:07-05:00, size 15.43 KiB
- Task ID: cron:4146a8cc1cca:9d089db1c53e458fa903b84404e38124

## Concepts
- himalaya CLI
- email envelope listing
- grep exclusion filter
- Gmail IMAP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
