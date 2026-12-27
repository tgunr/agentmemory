---
type: FileRead
title: Read /tmp/app_map.txt containing image tagging logic
description: post_tool_call hook captured read_file output for /tmp/app_map.txt
resource: agentmemory://observation/obs_muq3w14f_af589f32c632
tags: ["image metadata tagging", "XMP metadata writing", "taxonomy validation", "derived tags", "user overrides", "user tags", "confidence scoring", "fileread"]
timestamp: 2026-10-01T22:28:54.056952+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 2
confidence: 1
---
# Summary

The agent read /tmp/app_map.txt, which contains Python source for an image metadata tagging system. The file defines factory functions for derived tags, user overrides, and user tags, each enforcing a contract about which fields (confidence, confirmed_by, set_at_utc) may or may not be present. This matters because it captures the validation rules governing tag records before they are written to XMP metadata.

## Facts
- File /tmp/app_map.txt read: 72 lines, 2426 bytes, not truncated, not binary
- Imports write_xmp from imgtagplus.metadata; defines _tag_with and run functions
- make_derived_tag builds validated derived-tag record with confidence, must NOT carry confirmed_by
- make_override builds validated user-override record with old/new/reason/set_at_utc fields
- make_user_tag builds validated user-tag record with confirmed_by + set_at_utc, must NOT carry confidence
- TaxonomyError raised for invalid derived tag keys and invalid confirmed_by values
- USER_CONFIRMED_BY constant constrains confirmed_by to allowed values

## Concepts
- image metadata tagging
- XMP metadata writing
- taxonomy validation
- derived tags
- user overrides
- user tags
- confidence scoring

## Files
- `/tmp/app_map.txt`

_Importance: 2 · Confidence: 1_
