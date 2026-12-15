---
type: CommandRun
title: List email envelopes via himalaya
description: Executing himalaya CLI to retrieve recent email metadata
resource: agentmemory://observation/obs_mtt7rd35_f24ff4d78cd8
tags: ["IMAP protocol", "CLI email client", "JSON output parsing", "himalaya", "commandrun"]
timestamp: 2026-09-08T22:00:50.939361+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_170023
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the himalaya CLI. The output provides a JSON array of recent emails and includes several IMAP protocol warnings during the fetch process.

## Facts
- Command used: himalaya envelope list --account default --output json
- Output contains JSON list of email objects including id, flags, subject, from, to, date, and attachment status
- IMAP warnings detected: missing 'text' in imap_codec and missing 'UNSEEN OK untagged' response in imap_client
- One relevant email subject: "[tgunr/hermes-agent] Run failed: .github/workflows/install-e2e.yml - main (8630981)"

## Concepts
- IMAP protocol
- CLI email client
- JSON output parsing
- himalaya

## Files
- `.github/workflows/install-e2e.yml`

_Importance: 3 · Confidence: 1_
