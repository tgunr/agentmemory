---
type: FileRead
title: Inspect freefall protocol JSON schema for "say" message type
description: protocol/freefall-protocol.v1.json
resource: agentmemory://observation/obs_mxxh0lpb_e45c0dbaf787
tags: ["JSON Schema discriminated union", "protocol message envelope", "freefall protocol", "fileread"]
timestamp: 2026-12-21T16:09:52.607631+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

Read the freefall protocol v1 JSON schema to locate the "say" message definition and surrounding envelope structure. The schema uses a discriminated union via allOf/if-then on the type field to bind each message type to its data shape.

## Facts
- Protocol file is protocol/freefall-protocol.v1.json in /Users/davec/Work/freefall
- Message types include "say" among: answer.insert, draw.event, routines.set, session.created, computer.label.updated, computer.commands, computer.safety.started, computer.safety.finished, confirm.request, ink.draw, say, task.updated, clock.report, error, live.state, live.transcript, live.activity, ax.query
- Envelope fields: id (string, 1-128), session (string or null, max 128), ts (number >= 0), data (object)
- allOf conditionals map each type const to a $ref data schema (e.g. session.create -> SessionCreate, input.text.append -> InputTextAppend, input.audio.end -> Empty)

## Concepts
- JSON Schema discriminated union
- protocol message envelope
- freefall protocol

## Files
- `protocol/freefall-protocol.v1.json`

_Importance: 4 · Confidence: 1_
