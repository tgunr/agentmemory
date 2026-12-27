---
type: CommandRun
title: merge_tags override vs user confirmation test
description: Verified precedence when user confirms and overrides same tag axis
resource: agentmemory://observation/obs_murajbih_508e3c0e04d6
tags: ["tag merge precedence", "user override vs confirmation", "imgtagplus.tags.merge_tags", "commandrun"]
timestamp: 2026-10-02T18:22:44.484608+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

A Python one-liner verified that when a user has confirmed a tag and also submits an override targeting the same axis, the confirmed value wins and the override does not replace it. This corrects the prior assumption that override always wins, clarifying merge_tags precedence behavior.

## Facts
- Ran in /Users/davec/Desktop/DXF/imgtagplus-fork using .venv/bin/python
- Tested imgtagplus.tags.merge_tags with derived ENGRAVE, user-confirmed PROFILE_CUT, and override old=PROFILE_CUT new=POCKET_MILL on process axis
- Result: key=PROFILE_CUT, source=user_confirmed
- Override did not win; confirmed tag retained even when override targets same axis
- Exit code 0, no error

## Concepts
- tag merge precedence
- user override vs confirmation
- imgtagplus.tags.merge_tags

## Files
- `imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
