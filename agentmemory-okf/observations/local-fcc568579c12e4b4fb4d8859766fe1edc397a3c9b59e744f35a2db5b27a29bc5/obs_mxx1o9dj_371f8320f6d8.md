---
type: CommandRun
title: Himalaya Gmail envelope list executed via terminal
description: Listed Gmail email envelopes using himalaya CLI
resource: agentmemory://observation/obs_mxx1o9dj_371f8320f6d8
tags: ["himalaya email CLI", "Gmail IMAP envelope listing", "terminal email client", "commandrun"]
timestamp: 2026-12-21T09:00:22.519585+00:00
source: agentmemory
session_id: local-fcc568579c12e4b4fb4d8859766fe1edc397a3c9b59e744f35a2db5b27a29bc5
importance: 4
confidence: 1
---
# Summary

A terminal command ran the himalaya email CLI to list envelopes from a Gmail account with a page size of 20. The command completed successfully in 3103ms, returning a formatted table of email metadata including subjects from Quora Digest, a Hermes Agent thread from davec@mac.com, and a Tailscale welcome message. The output was piped through head -45 and appears truncated in the observation.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2&>1 | head -45
- Tool: terminal, duration 3103ms, status ok, is_error false
- Task ID: cron:4146a8cc1cca:10eaa4fc2a8e4e438c731e8049e5619d
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Senders include Quora Digest, davec@mac.com (Hermes Agent thread), Team Tailscale, Nextdoor Local News
- Output truncated after approximately 12 email rows

## Concepts
- himalaya email CLI
- Gmail IMAP envelope listing
- terminal email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
