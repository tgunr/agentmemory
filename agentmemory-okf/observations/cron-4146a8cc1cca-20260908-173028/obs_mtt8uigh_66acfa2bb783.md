---
type: CommandRun
title: List Himalaya mail envelopes
description: Attempted to list mail envelopes sorted by date using himalaya CLI
resource: agentmemory://observation/obs_mtt8uigh_66acfa2bb783
tags: ["CLI argument error", "IMAP protocol warnings", "himalaya email client", "email envelope", "commandrun"]
timestamp: 2026-09-08T22:31:17.482269+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_173028
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes sorted by date, but the CLI command failed due to an argument error. A fallback command successfully listed the most recent envelopes, revealing system notifications and news.

## Facts
- Command `himalaya envelope list --account default -s date` failed because `-s` was misinterpreted as `--page-size` expecting a number.
- Successfully retrieved a list of recent mail envelopes using the fallback command.
- Recent mail subjects include notifications regarding [tgunr/hermes-agent] failures and various news items.
- IMAP warnings detected: missing 'text' rectification and unsolicited HIGHESTMODSEQ response.

## Concepts
- CLI argument error
- IMAP protocol warnings
- himalaya email client
- email envelope

## Files
- `.github/workflows/install-e2e.yml`

_Importance: 3 · Confidence: 1_
