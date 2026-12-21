---
type: file_edit
title: Add TF_USE_LEGACY_KERAS env var before TF imports
description: patch applied to stems_to_midi.py for Keras compatibility
resource: agentmemory://observation/obs_mtnceqs4_b2c2a78ee860
tags: ["TensorFlow Keras compatibility", "environment variable workaround", "basic-pitch MIDI conversion", "file_edit"]
timestamp: 2026-09-04T19:24:23.183285+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

A patch inserted the TF_USE_LEGACY_KERAS=1 environment variable assignment immediately after the import block in stems_to_midi.py. This ensures TensorFlow uses the legacy Keras backend before any TF imports occur, likely to maintain compatibility with Spotify's basic-pitch library. The edit passed lint checks successfully.

## Facts
- Inserted os.environ["TF_USE_LEGACY_KERAS"] = "1" after imports in /private/tmp/stems_to_midi.py
- Variable must be set before TensorFlow imports to force legacy Keras backend
- Patch lint status: ok
- File converts audio stems to MIDI using Spotify basic-pitch
- macOS resolved /tmp path to /private/tmp/stems_to_midi.py

## Concepts
- TensorFlow Keras compatibility
- environment variable workaround
- basic-pitch MIDI conversion

## Files
- `/private/tmp/stems_to_midi.py`

_Importance: 5 · Confidence: 1_
