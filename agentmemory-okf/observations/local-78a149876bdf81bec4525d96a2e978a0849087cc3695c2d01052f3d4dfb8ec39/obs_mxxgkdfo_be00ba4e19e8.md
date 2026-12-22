---
type: Search
title: Located 'say' verb usages in freefall server code
description: Grep for "say" across server, brain, and act modules to understand client communication protocol
resource: agentmemory://observation/obs_mxxgkdfo_be00ba4e19e8
tags: ["server dispatch command protocol", "WebSocket emit say event", "client-server communication", "search"]
timestamp: 2026-12-21T15:57:15.396380+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

The agent searched for "say" usages to understand how the agent communicates with the client through the server protocol. The findings show "say" is a command verb dispatched from dispatch.py that emits a "say" event with text to the client, and session.py response strings instruct users to verbally report back (e.g., after scrolling or clicking). No say logic exists in the brain or act/events modules.

## Facts
- src/freefall/server/dispatch.py:281-282: when cmd.verb == "say", it runs await s.emit("say", text=cmd.args["text"])
- src/freefall/server/dispatch.py:349: emits a "say" event with text=CLIPBOARD_NOTICE
- src/freefall/server/dispatch.py:146-148 docstring: keys the client says are down (client.state `held`) are named as control/option/etc. when ctrl, alt, win are sent
- src/freefall/server/session.py:1324: "no_change" response instructs "Point at what should scroll and say it again."
- src/freefall/server/session.py:1345: a typed "click" asks the user to point and say it
- src/freefall/server/session.py:934 references "say line, public #1164): the caller should bring the question back"
- No matches for "say" in src/freefall/brain/*.py or src/freefall/act/events.py (output after === was empty)

## Concepts
- server dispatch command protocol
- WebSocket emit say event
- client-server communication

## Files
- `src/freefall/server/dispatch.py`
- `src/freefall/server/session.py`

_Importance: 2 · Confidence: 1_
