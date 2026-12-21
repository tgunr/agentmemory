---
type: FileRead
title: Read tag validation and record builders in tags.py
description: Read lines 320-364 of tags.py; file is 641 lines total
resource: agentmemory://observation/obs_muqhq3t9_6f8ce5406c2a
tags: ["Python record builders", "taxonomy validation", "user tag schema", "override records", "fileread"]
timestamp: 2026-10-02T04:56:12.234984+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 2
confidence: 1
---
# Summary

The read inspected tag-record construction and validation helpers in imgtagplus tags.py. It clarifies that user assertions are represented with confirmed_by and set_at_utc but no confidence, while overrides record the old and new axis values.

## Facts
- Read /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py with offset 320 and limit 45, returning lines 320-364 out of 641 total lines (27899 bytes) and truncated.
- Lines 320-323 show a tag-record construction with canonical key, label_for(canonical) label, and validate_confidence(confidence).
- make_user_tag(axis, key, confirmed_by="user", set_at_utc=None) builds a validated user-tag record containing key, label, confirmed_by, and set_at_utc.
- make_user_tag validates axis and value keys with validate_axis_key and validate_value_key, and raises TaxonomyError when confirmed_by is not in USER_CONFIRMED_BY.
- User tags must not carry confidence because the contract forbids assigning confidence to a human assertion; make_user_tag omits confidence and defaults set_at_utc to _utc_now_iso().
- make_override(axis, old, new, reason="", set_at_utc=None) builds a validated user-override record; new must be a legal axis value and old records what the analyzer, with the observation truncated there.

## Concepts
- Python record builders
- taxonomy validation
- user tag schema
- override records

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 2 · Confidence: 1_
