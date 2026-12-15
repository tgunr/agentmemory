---
type: file_edit
title: Update kilo_usage.py provider logic
description: Enhancing provider labeling and adding Kilo billing detection
resource: agentmemory://observation/obs_mxnn79ky_92f9bd8e3c78
tags: ["provider labeling", "billing detection", "string parsing", "Python", "file_edit"]
timestamp: 2026-12-14T19:05:19.426505+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 5
confidence: 1
---
# Summary

The script was patched to improve how provider labels are extracted from complex strings and to implement a reliable check for Kilo billing usage by cross-referencing provider names with the base URL.

## Facts
- Updated `provider_label` to handle colon-separated vendor strings (e.g., "custom:kilocode").
- Added `is_kilo_billing` function to detect Kilo-billed sessions based on provider name and `KILO_GATEWAY_HOST`.
- Kilo billing detection accounts for multiple provider aliases: `kilocode`, `custom:kilocode`, `kilo`, `auto`, and `custom`.

## Concepts
- provider labeling
- billing detection
- string parsing
- Python

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 5 · Confidence: 1_
