---
type: file_edit
title: Update secret hygiene documentation
description: Refining git-filter-repo usage and memory store considerations
resource: agentmemory://observation/obs_mxowl5eo_cc680c76cf17
tags: ["secret hygiene", "git filter-repo", "data scrubbing", "agent memory stores", "leaked token remediation", "file_edit"]
timestamp: 2026-12-15T16:15:49.920058+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 5
confidence: 1
---
# Summary

The documentation in references/leaked-token-git-history.md was updated to provide more critical operational details for scrubbing secrets. It now includes warnings about git-filter-repo idempotency and the necessity of searching agent memory directories for residual leaked tokens.

## Facts
- Added warning about git-filter-repo re-running behavior (it starts over if options change).
- Added guidance to check memory stores (SQLite, JSONL, OKF) for leaked tokens in directories like ~/.agentmemory and agentmemory-okf/.
- Emphasized that fixing a single repo copy is insufficient if the token exists in other volumes or agent memory stores.

## Concepts
- secret hygiene
- git filter-repo
- data scrubbing
- agent memory stores
- leaked token remediation

## Files
- `references/leaked-token-git-history.md`

_Importance: 5 · Confidence: 1_
