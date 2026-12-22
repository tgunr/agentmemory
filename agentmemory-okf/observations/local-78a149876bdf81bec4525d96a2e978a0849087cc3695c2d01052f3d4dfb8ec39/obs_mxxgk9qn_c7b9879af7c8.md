---
type: Search
title: Grep 'say' references in session.py and loop.py
description: Searching the freefall repo to trace how say/talk lines are recorded and surfaced
resource: agentmemory://observation/obs_mxxgk9qn_c7b9879af7c8
tags: ["say command tracking", "self.said buffer", "voice agent loop", "session/session.py", "brain/loop.py", "speech-to-text whisper-local", "search"]
timestamp: 2026-12-21T15:57:10.607023+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

A grep across the freefall codebase traced how "say" lines are tracked in the agent loop and referenced in the server session. The loop maintains a self.said buffer used for summaries and to mark turns as "asked", while session.py references "say" mainly in comments about speech and client interactions. This establishes where voice/talk output is recorded and reported.

## Facts
- In src/freefall/brain/loop.py line 511, self.said: list[str] is initialized to store say lines in order (guide answers, follow-up context).
- In loop.py lines 1376 and 1379, cmd.args["text"] is appended to self.said when a say command executes.
- In loop.py line 2500, result.summary is set from self._done_summary or the joined last two said entries, or the fallback "answered".
- In loop.py lines 2506-2507, when a question is posed, result.status is set to "asked" and logged with said=self.said[-1].
- In src/freefall/server/session.py, "say" appears mostly in comments (e.g., line 934: 'say line, public #1164'), covering speech-to-text (whisper-local), live state errors, MAX_TALK_S caps, and the model asking the user a question.
- The grep command searched for "say" in session.py and "on_say|sayer|def print\b|self.said" in loop.py, returning exit code 0 with no errors.

## Concepts
- say command tracking
- self.said buffer
- voice agent loop
- session/session.py
- brain/loop.py
- speech-to-text whisper-local

## Files
- `src/freefall/brain/loop.py`
- `src/freefall/server/session.py`

_Importance: 4 · Confidence: 1_
