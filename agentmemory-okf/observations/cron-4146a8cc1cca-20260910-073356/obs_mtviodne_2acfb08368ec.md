---
type: CommandRun
title: List email envelopes via Himalaya
description: Using himalaya CLI to fetch recent emails
resource: agentmemory://observation/obs_mtviodne_2acfb08368ec
tags: ["IMAP protocol", "CLI email client", "himalaya CLI", "email envelope", "commandrun"]
timestamp: 2026-09-10T12:41:59.824811+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_073356
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the current date using the himalaya CLI. The output contains several IMAP protocol warnings but successfully displays a table of recent emails, including notifications about failed build cache populations and E2E installs.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP warnings present regarding missing 'text' in response and HIGHESTMODSEQ unsolicited status
- Retrieved 5 recent emails with IDs ranging from 112152 to 112156
- Relevant subjects include build failures for 'tgunr/warp' and 'tgunr/hermes-agent'

## Concepts
- IMAP protocol
- CLI email client
- himalaya CLI
- email envelope

_Importance: 3 · Confidence: 1_
