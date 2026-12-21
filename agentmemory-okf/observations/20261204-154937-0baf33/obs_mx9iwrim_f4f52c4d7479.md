---
type: file_edit
title: Added two security tests to test_tagged.py
description: Inserted before test_bad_tag_aborts_before_publication via patch
resource: agentmemory://observation/obs_mx9iwrim_f4f52c4d7479
tags: ["security testing", "path traversal prevention", "cache integrity", "pytest", "file_edit"]
timestamp: 2026-12-04T21:56:24.526381+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 6
confidence: 1
---
# Summary

A patch inserted two new security-focused test methods into test_tagged.py. The tests guard against publishing stale cache entries via a malicious rsvg-convert wrapper and against symlinked source trees escaping the tmp sandbox even when mount checks are overridden. The edit applied cleanly with lint passing.

## Facts
- Modified /tmp/hermes-verify-panel-audit/test_tagged.py (resolved: /private/tmp/hermes-verify-panel-audit/test_tagged.py)
- Added test_change_during_render_cannot_publish_stale_entry: creates a wrapper rsvg-convert that touches the last argument, asserts scan fails and red.svg is not published
- Added test_symlinked_test_tree_cannot_escape_tmp: symlinks /etc as tmp/outside, runs RENDERER with --test-no-mount-check, asserts non-zero exit and 'test override limited' in stderr
- Patch applied successfully; lint status ok; task_id sa-0-b3f21736

## Concepts
- security testing
- path traversal prevention
- cache integrity
- pytest

## Files
- `/tmp/hermes-verify-panel-audit/test_tagged.py`

_Importance: 6 · Confidence: 1_
