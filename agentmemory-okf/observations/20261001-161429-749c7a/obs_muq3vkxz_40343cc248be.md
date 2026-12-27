---
type: FileRead
title: merge_tags function read from tagapi.txt
description: /tmp/tagapi.txt lines 14-73 of 275 total lines
resource: agentmemory://observation/obs_muq3vkxz_40343cc248be
tags: ["tag classification precedence", "merge_tags", "derived tags", "user overrides", "sticky deletions", "fileread"]
timestamp: 2026-10-01T22:28:33.092078+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Read the merge_tags function from /tmp/tagapi.txt, which implements tag resolution precedence logic for image classification. The function applies a four-level precedence system where user-confirmed tags override user overrides, which override unvetted user tags, which override derived tags. Human deletions are sticky and suppress derived tag re-emission. Output was truncated at line 73 of 275 total lines.

## Facts
- Read /tmp/tagapi.txt with offset=14 and limit=60; output truncated at line 73
- File has 275 total lines and 10471 bytes; hint suggests offset=74 to continue
- merge_tags(derived_tags, user_tags, user_overrides, user_deletions) resolves effective classification for one image
- Precedence per axis: user_tags confirmed_by "user" > user_overrides > user_tags confirmed_by "unvetted"/"taxonomy_owner" > derived_tags (suppressed below DERIVED_CONFIDENCE_THRESHOLD)
- user_deletions are sticky: deleted axes are dropped and not re-emitted from derived tags
- Returns {} when nothing survives; contract forbids synthesizing an UNCATEGORIZED placeholder
- Depends on AXES, normalize_key, label_for, and DERIVED_CONFIDENCE_THRESHOLD

## Concepts
- tag classification precedence
- merge_tags
- derived tags
- user overrides
- sticky deletions

## Files
- `/tmp/tagapi.txt`

_Importance: 4 · Confidence: 1_
