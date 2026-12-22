---
type: file_write
title: Order request value objects with canonical binding
description: Python module for order parsing, validation, and hash-based order integrity
resource: agentmemory://observation/obs_mxuemfr5_1619d1e43d5d
tags: ["dataclass", "canonical binding", "SHA-256 hash", "order validation", "address masking", "GR-02 GR-03 GR-05", "file_write"]
timestamp: 2026-12-19T12:39:33.953791+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 7
confidence: 1
---
# Summary

Python source defining order request value objects, money/quantity/address parsing helpers, and canonical order binding. The design ensures any modification to order contents changes the canonical hash, preventing stale confirmation tokens from submitting different orders per requirements GR-02, GR-03, and GR-05. Address masking avoids logging full addresses while preserving hash integrity.

## Facts
- OrderRequest dataclass validates ASIN (bare or URL), quantity 1-10, and optional non-empty shipping option
- Canonical binding computes a SHA-256 hash over order fields so any change to what is bought invalidates stale confirmation tokens (GR-02, GR-03, GR-05)
- parse_money rejects negative amounts and unparseable prices, raising SummaryIncomplete
- normalize_address collapses whitespace and casefolds text for hashing only
- mask_address keeps last two address components and redacts ZIP for safe logging
- Summary dataclass binds asin, quantity, totals, address hash, and shipping into canonical_hash via JSON serialization

## Concepts
- dataclass
- canonical binding
- SHA-256 hash
- order validation
- address masking
- GR-02 GR-03 GR-05

## Files
- `order_request.py`

_Importance: 7 · Confidence: 1_
