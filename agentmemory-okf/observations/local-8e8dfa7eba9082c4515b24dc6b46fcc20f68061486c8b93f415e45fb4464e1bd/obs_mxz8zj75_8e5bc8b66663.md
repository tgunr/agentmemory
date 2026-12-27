---
type: CommandRun
title: himalaya envelope list verified INBOX access
description: Listed 5 most recent email envelopes from default INBOX via Himalaya CLI and parsed JSON output
resource: agentmemory://observation/obs_mxz8zj75_8e5bc8b66663
tags: ["Himalaya email CLI", "IMAP envelope listing", "JSON output parsing", "commandrun"]
timestamp: 2026-12-22T22:00:38.129222+00:00
source: agentmemory
session_id: local-8e8dfa7eba9082c4515b24dc6b46fcc20f68061486c8b93f415e45fb4464e1bd
importance: 4
confidence: 1
---
# Summary

A terminal command ran the Himalaya email CLI to list the 5 most recent INBOX envelopes as JSON, then a Python snippet validated the file parses as a dict containing an 'envelopes' array. The command succeeded, confirming Himalaya can access the default account and retrieve envelope metadata including sender, subject, date, size, and flags.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m INBOX -s 5 --json redirected to /tmp/hermes-verify-env.json
- Exit code 0, no error; Python json.load confirmed result is a dict with key 'envelopes'
- 5 envelopes returned, all flagged \Seen (iana: seen)
- Sample senders: Trending on Nextdoor (STOP!!), Office of Rep. Luttrell (Congressman Luttrell Monthly Update), Amazon.com (Shipped 1 item: Automotive)
- Dates range from 2026-12-22T21:11:39Z to 2026-12-22T21:53:34Z; sizes 62791–135215 bytes
- Task ID: cron:4146a8cc1cca:20d02b91cd674f25988246ce3cd0ce66; duration 1077 ms

## Concepts
- Himalaya email CLI
- IMAP envelope listing
- JSON output parsing

## Files
- `/tmp/hermes-verify-env.json`
- `/tmp/hermes-verify-env.err`

_Importance: 4 · Confidence: 1_
