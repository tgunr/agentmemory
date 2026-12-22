---
type: file_edit
title: Refactor ledger submission calls in checkout.py
description: Replaced begin_attempt + consume_nonce with start_submission
resource: agentmemory://observation/obs_mxuepkq7_d2ac9e45e34a
tags: ["patch", "refactoring", "ledger API", "file_edit"]
timestamp: 2026-12-19T12:42:00.367342+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 5
confidence: 1
---
# Summary

A patch consolidated two ledger method calls (begin_attempt and consume_nonce) into a single start_submission call in the checkout flow. This simplifies submission logic by combining nonce consumption and attempt initiation into one method.

## Facts
- Modified /home/davec/.hermes/kanban/workspaces/t_f40bd249/amazon-access/src/amazon_access/checkout.py
- Removed two lines: self.ledger.begin_attempt(digest) and self.ledger.consume_nonce(parsed.nonce, digest)
- Added one line: self.ledger.start_submission(digest, parsed.nonce)
- Patch applied successfully, lint status ok, duration 121ms

## Concepts
- patch
- refactoring
- ledger API

## Files
- `/home/davec/.hermes/kanban/workspaces/t_f40bd249/amazon-access/src/amazon_access/checkout.py`

_Importance: 5 · Confidence: 1_
