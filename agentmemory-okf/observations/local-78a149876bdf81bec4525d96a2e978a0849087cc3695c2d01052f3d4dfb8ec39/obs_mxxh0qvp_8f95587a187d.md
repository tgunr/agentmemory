---
type: CommandRun
title: Inspect freefall protocol Say/SayEvent definitions
description: Query protocol/freefall-protocol.v1.json for Say and SayEvent schema entries
resource: agentmemory://observation/obs_mxxh0qvp_8f95587a187d
tags: ["JSON schema", "protocol event", "SayEvent", "commandrun"]
timestamp: 2026-12-21T16:09:59.317650+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

The command checked the protocol schema for Say and SayEvent definitions. Only SayEvent is defined; it represents a brain-to-client "say" event carrying a required text string.

## Facts
- Command ran in /Users/davec/Work/freefall and inspected protocol/freefall-protocol.v1.json.
- The $defs entry for "Say" returned null, so no standalone Say definition exists.
- The $defs entry for "SayEvent" defines an object with x-events ["say"].
- SayEvent has x-direction "brain-to-client" and x-swift "SayEvent".
- SayEvent requires "text", has additionalProperties false, and text is a string.
- SayEvent example text is "This is a dry run.".

## Concepts
- JSON schema
- protocol event
- SayEvent

## Files
- `protocol/freefall-protocol.v1.json`

_Importance: 3 · Confidence: 1_
