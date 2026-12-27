---
type: CommandRun
title: Himalaya version checked; envelope list failed on invalid argument
description: Attempted to list envelopes for account default on 2026-12-24
resource: agentmemory://observation/obs_my1nrzd3_913b91ed14a6
tags: ["himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-24T14:30:12.423877+00:00
source: agentmemory
session_id: local-3948ae970a9e867cf7021c1eb80a346304ed5c820822d2e68f39a9864e5a2172
importance: 3
confidence: 1
---
# Summary

Himalaya is installed and available, but the envelope listing syntax used an unsupported positional `date` argument. The correct date-filtering options need to be determined before listing messages.

## Facts
- Himalaya version is v2.1.0 with smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir support.
- The build is macOS aarch64.
- Command `/opt/homebrew/bin/himalaya envelope list --account default date 2026-12-24` failed with "unexpected argument 'date' found".
- Exit code was 0 because the command chained with `;` and only the final tail pipeline's status was reported.

## Concepts
- himalaya CLI
- email envelope listing

_Importance: 3 · Confidence: 1_
