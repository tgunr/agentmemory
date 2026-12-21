---
type: CommandRun
title: List email envelopes via himalaya CLI
description: himalaya envelope list --account default after 2026-08-28
resource: agentmemory://observation/obs_mtq8m1ve_80174bc551c2
tags: ["himalaya email CLI", "IMAP envelope listing", "email client", "commandrun"]
timestamp: 2026-09-06T20:01:24.214521+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_150032
importance: 3
confidence: 1
---
# Summary

Ran himalaya to list email envelopes from the default account after 2026-08-28. The command succeeded, returning 10 messages with benign IMAP rectification warnings in stderr. Notable items include two Google security alerts and a GitHub notification about a personal access token found in a commit.

## Facts
- Command: himalaya envelope list --account default after 2026-08-28
- Exit code: 0, no error
- Benign IMAP warnings about missing text and UNSEEN responses emitted to stderr
- 10 email envelopes listed with IDs 112076 through 112090
- Messages dated 2026-09-06 between 01:27-07:00 and 11:10-17:58 UTC
- Senders include Google (2 security alerts), GitHub (PAT found in commit), Quora Digest, History, Makera, Taskade, Dave Carlton

## Concepts
- himalaya email CLI
- IMAP envelope listing
- email client

_Importance: 3 · Confidence: 1_
