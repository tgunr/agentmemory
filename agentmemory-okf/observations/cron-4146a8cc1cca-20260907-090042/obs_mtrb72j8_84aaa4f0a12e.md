---
type: CommandRun
title: List email envelopes via himalaya
description: Attempting to list all envelopes and INBOX envelopes for 2026-09-07
resource: agentmemory://observation/obs_mtrb72j8_84aaa4f0a12e
tags: ["IMAP", "CLI query syntax", "email envelope", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T14:01:30.254359+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_090042
importance: 3
confidence: 1
---
# Summary

The user attempted to list emails for a specific date using the himalaya CLI. While the general list worked, the filtered search for the INBOX folder failed due to a query syntax error in the himalaya search parser.

## Facts
- Command `himalaya envelope list` successfully listed 5 recent email envelopes.
- The second part of the command failed with a syntax error: `cannot parse search emails query folder INBOX date 2026-09-07`.
- The parser expected `from` or `flag` instead of `date` when following a folder specification.
- IMAP warnings were observed regarding `HIGHESTMODSEQ` and missing `UNSEEN` responses.

## Concepts
- IMAP
- CLI query syntax
- email envelope
- himalaya CLI

_Importance: 3 · Confidence: 1_
