---
type: Search
title: Search tags_view.py for derived_tags immutability doc
description: Content search returned 141 matches, truncated, showing lines 540-589
resource: agentmemory://observation/obs_muqm5ani_775c2b5032fb
tags: ["search_files", "derived_tags", "build_feedback_artifact", "feedback_for_future_scans", "Python mappings", "human-in-the-loop feedback", "search"]
timestamp: 2026-10-02T06:59:59.403416+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

The search targeted /tmp/tags_view.py for the statement that derived_tags are never mutated in place, but the truncated results displayed a different region, the build_feedback_artifact function and a preceding truncation helper. build_feedback_artifact compiles a feedback_for_future_scans artifact from explicitly human-confirmed axes, deletions, and overrides, returning an empty dict when no human input exists. The search output was truncated at 141 matches, so further offsets or a narrower pattern would be needed to locate the actual docstring statement.

## Facts
- Search pattern was "``derived_tags`` are never mutated in place" in /tmp/tags_view.py with context=70 and output_mode=content.
- Result reported total_count 141 and truncated=true with total_count_is_lower_bound=true; hint suggests offset=50 or a narrower pattern/file_glob.
- Lines 540-543 show a truncation helper returning "" for falsy text, else prefix of max(1, length) characters followed by "*".
- Lines 546-589 define build_feedback_artifact(*, file_hash, user_tags, user_deletions, user_overrides, applied_at_utc) returning dict[str, Any], documented as building the feedback_for_future_scans artifact.
- The artifact records only user_confirmed_axes (records where confirmed_by == "user"), user_deleted_axes (sorted unique deletion axes via _deletion_axis), and user_overrides (axis to {old, new, reason}).
- Axes with no human input are omitted, and when there are no confirmed axes, deletions, or overrides the function returns {}.
- Keys are normalized with normalize_key; iterations are restricted to the AXES constant; override reason defaults to an empty string.
- The visible output did not include the searched docstring phrase itself, only surrounding helper and feedback artifact code.

## Concepts
- search_files
- derived_tags
- build_feedback_artifact
- feedback_for_future_scans
- Python mappings
- human-in-the-loop feedback

## Files
- `/tmp/tags_view.py`

_Importance: 3 · Confidence: 1_
