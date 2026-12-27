---
type: file_edit
title: Switch cron job delivery from BlueBubbles to local
description: Patched two entries in Hermes cron jobs.json
resource: agentmemory://observation/obs_mt5jnc6n_054b883b7d40
tags: ["cron job delivery configuration", "Hermes cron", "BlueBubbles", "inference config drift", "model pinning", "local delivery", "file_edit"]
timestamp: 2026-08-23T08:27:10.299235+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

A post-tool patch updated Hermes cron job delivery settings in jobs.json, changing two entries from BlueBubbles to local. This changes delivery for a previously skipped job and for a job that had a BlueBubbles connection failure. The patch succeeded and lint passed, but the drift-skipped job still needs explicit provider and model pinning.

## Facts
- Replaced all occurrences of "deliver": "bluebubbles" with "deliver": "local" in /Users/davec/.hermes/cron/jobs.json.
- Two job entries were changed: one near line 75 had last_status error and a drift_skip guard message; the other near line 120 had last_status ok and a prior BlueBubbles connection delivery error.
- The drift_skip error says the global inference config drifted from tencent/hy3:free to upstage/solar-pro4:free and the unpinned job 9dfd463ca7d0 was skipped to prevent unintended spend; no inference call was made.
- The job remains skipped until pinned explicitly with hermes cron edit 9dfd463ca7d0 by setting provider and model, or until the original values are restored; issue reference #44585.
- The other entry had last_delivery_error: BlueBubbles failed to connect to server.
- Patch reported success and lint status ok.

## Concepts
- cron job delivery configuration
- Hermes cron
- BlueBubbles
- inference config drift
- model pinning
- local delivery

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
