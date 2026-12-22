---
type: Search
title: Search for reply cutoff and mid-sentence handling
description: Grep of /Users/davec/Work/freefall for "cut off", "cutoff", "too short", "stops mid", "mid-sentence" in Swift/Python/Markdown files
resource: agentmemory://observation/obs_mxxgkifv_ce250d719ec2
tags: ["reply cutoff at token limit", "half-written last line not executed", "mid-sentence tool use", "VAD hangover", "gesture mid-hold stop", "safety gate fallback", "search"]
timestamp: 2026-12-21T15:57:21.883054+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

A codebase-wide grep located existing handling and tests around replies that get cut off at the model token limit, including the warning message that half-written trailing commands do not execute. It also surfaced related mid-sentence behaviors in live agents, audio VAD hangover tuning, gesture hold-stop, and safety gating. Useful for understanding or extending cutoff detection and messaging.

## Facts
- src/freefall/brain/loop.py:1948 builds a message: "Your reply was cut off at the token limit, so its last line {cut[:80]!r} did not run."
- docs/release-notes/v0.3.0.md:125 notes a reply cut off at the model's length limit does not run its half-written last line.
- tests/test_reply_cut.py:44 asserts "cut off at the token limit" is in the told message and "'click 640 3' did not run" is included.
- tests/test_reply_cut.py:52 asserts "cut off at the token limit" is in the told message and "no valid command lines" is not in it.
- src/freefall/live/agent.py:38 instructs acting with tools as soon as the request is clear, even mid-sentence, keeping spoken replies to a few words and never reading out coordinates.
- src/freefall/audio/vad.py:11 records that a shorter hangover was measured and dropped: below 500 ms it cut off words.
- src/freefall/live/gemini.py:158 comments that a reply can be just cut off, and LiveAgent clears its reply on.
- src/freefall/point/gestures.py:13 notes a run that stops mid-hold leaves no button down in the target app.
- src/freefall/safety/gate.py:785 contains a note that mid-sentence Markdown code and prose are not handled, with linear fallback one step back per.
- tests/test_owner_token.py:208 asserts take_owner_token() is None, too short to be the app's random token.

## Concepts
- reply cutoff at token limit
- half-written last line not executed
- mid-sentence tool use
- VAD hangover
- gesture mid-hold stop
- safety gate fallback

## Files
- `src/freefall/brain/loop.py`
- `src/freefall/live/agent.py`
- `src/freefall/live/gemini.py`
- `src/freefall/audio/vad.py`
- `src/freefall/point/gestures.py`
- `src/freefall/safety/gate.py`
- `tests/test_reply_cut.py`
- `tests/test_owner_token.py`
- `docs/release-notes/v0.3.0.md`

_Importance: 3 · Confidence: 1_
