---
type: CommandRun
title: Search gmail envelopes for deadline
description: Executing himalaya envelope search via terminal
resource: agentmemory://observation/obs_mxoxa5qb_027c8c1e55e2
tags: ["CLI search", "himalaya", "gmail envelope", "commandrun"]
timestamp: 2026-12-15T16:35:16.739705+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 2
confidence: 1
---
# Summary

The user attempted to search for Gmail envelopes containing the word "deadline" in the subject line using the himalaya CLI. No matching envelopes were found in the account.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 100 --json "subject deadline"
- The search returned an empty list of envelopes: {"envelopes":[]}
- Exit code was 0 (success)

## Concepts
- CLI search
- himalaya
- gmail envelope

_Importance: 2 · Confidence: 1_
