---
type: FileRead
title: Read normalized Item contract module
description: Core data model shared by Reddit and web/RSS collectors
resource: agentmemory://observation/obs_mxw1x1er_bbaf3d0e05eb
tags: ["Item contract / data model", "JSONL persistence", "URL canonicalization and tracking parameter removal", "HTML stripping and text normalization", "fileread"]
timestamp: 2026-12-20T16:19:25.923236+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 7
confidence: 1
---
# Summary

Read a Python module defining the shared Item contract used across collectors. The module serializes items as JSONL and provides URL canonicalization (stripping tracking parameters) and HTML-to-text cleaning. This is a central data model that decouples collectors from downstream consumers like the classifier and daily report.

## Facts
- Defines Item dataclass with stable contract keys: source_id, source_type, url, canonical_url, title, text, author, created_utc, fetched_at
- CONTRACT_KEYS tuple enumerates keys every serialized item carries; extra dict holds collector-specific fields outside the contract
- Helpers include strip_tags, clean_text, collapse_whitespace, canonicalize_url, to_epoch, append_items, read_items
- _TRACKING_PARAMS removes campaign/click tracking query params (utm_, pk_, mtm_, hsa_ prefixes) for URL dedupe via canonicalize_url
- Items are persisted as one JSON object per line (JSONL), append-only and streamable
- Used by Reddit collector and generic web/RSS collector; classifier and daily report depend on the contract

## Concepts
- Item contract / data model
- JSONL persistence
- URL canonicalization and tracking parameter removal
- HTML stripping and text normalization

## Files
- `item.py`

_Importance: 7 · Confidence: 1_
