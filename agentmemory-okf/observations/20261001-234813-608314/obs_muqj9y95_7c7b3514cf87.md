---
type: conversation
title: Correction: Criterion 5 overstated — rescan demotes user confirmations
description: Card t_5dcb6595; independent verification t_78016498 found a defect in _refresh_scan_feedback
resource: agentmemory://observation/obs_muqj9y95_7c7b3514cf87
tags: ["user_tags", "confirmed_by", "rescan", "artifact regeneration", "_refresh_scan_feedback", "mutation testing", "regression tests", "kanban card", "conversation"]
timestamp: 2026-10-02T05:39:37.767031+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 7
confidence: 1
---
# Summary

The agent posted a correction on card t_5dcb6595 admitting Criterion 5 was overstated after independent verification t_78016498 exposed a rescan bug in _refresh_scan_feedback. The bug demotes the user's confirmed axis to "unvetted", which can cause the confirmation to be lost through artifact regeneration and a subsequent rescan. A follow-up task t_9d07b2ef is needed for the fix and regression tests.

## Facts
- Independent verification t_78016498 (run on systems for context independence) falsified part of Criterion 5; the agent reproduced the defect before accepting the verdict.
- Defect: _refresh_scan_feedback in imgtagplus/app.py:70-82 (added in commit 44d8d12) writes every resolved axis into user_tags with confirmed_by: "unvetted", so a rescan demotes the user's own confirmed record; the next artifact regeneration drops that axis from user_confirmed_axes, and a following rescan lets the analyzer guess win — the human confirmation is eventually lost.
- Repro before/after rescan: BEFORE process = {'key': 'PROFILE_CUT', 'confirmed_by': 'user', 'set_at_utc': '2026-10-01T20:07:00Z'}; AFTER process = {'confirmed_by': 'unvetted', 'key': 'PROFILE_CUT', 'label': 'Profile Cut'}. confirmed_by preserved: False; set_at_utc preserved: False; untouched derived axis leaked into user_tags: True.
- The agent's mutation check only proved the written tests would fail without each fix, not that the behavior was correct; all 36 tests passed against the bug because none covered "confirm → rescan → regenerate artifact → rescan".
- Verdicts: C1 CRUD pass, C2 persistence/atomicity/XMP pass, C3 validation pass, C4 precedence + sticky deletions pass, C5 partial (defect above). The six other defects and fixes in 44d8d12 were confirmed correct.
- Follow-up: task t_9d07b2ef (fix with required regression tests); comment_id 13 posted on task t_5dcb6595.

## Concepts
- user_tags
- confirmed_by
- rescan
- artifact regeneration
- _refresh_scan_feedback
- mutation testing
- regression tests
- kanban card

## Files
- `imgtagplus/app.py`

_Importance: 7 · Confidence: 1_
