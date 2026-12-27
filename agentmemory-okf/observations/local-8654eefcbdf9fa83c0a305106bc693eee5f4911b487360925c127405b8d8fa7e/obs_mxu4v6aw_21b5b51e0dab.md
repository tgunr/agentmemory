---
type: FileRead
title: Read pickup.py delegation workflow module
description: reminders-kanban plugin workflow/pickup.py first 200 lines
resource: agentmemory://observation/obs_mxu4v6aw_21b5b51e0dab
tags: ["SQLite state machine", "delegation workflow", "reminders-kanban", "pickup workflow", "fileread"]
timestamp: 2026-12-19T08:06:25.448693+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A terminal command displayed the first 200 lines of pickup.py, revealing a SQLite-backed delegation state machine for reminders-kanban. The module implements identity validation, revision-tracked state persistence, install-bound security checks using a signing key hash, and refusal-based gating to prevent concurrent pickup operations while allowing the original issuer to reply.

## Facts
- File path: /home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/workflow/pickup.py
- Defines SCHEMA with SQLite tables pickup_state, pickup_operations, pickup_guard
- Constants: MAX_DIGESTS = 2048, MAX_ID_BYTES = 1024
- ISSUER_MAY_REPLY gates: switch_pending, pickup_on_other_mac
- Refusal exception carries status/reason answer dict for conflict responses
- uuid() validates UUID identity; participant() validates install/mac participant dict
- state()/save()/changed() manage revision-tracked JSON state in pickup_state table
- bound() enforces install_changed via sha256 hash of first 33 bytes of pickup-signing.key

## Concepts
- SQLite state machine
- delegation workflow
- reminders-kanban
- pickup workflow

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/workflow/pickup.py`

_Importance: 4 · Confidence: 1_
