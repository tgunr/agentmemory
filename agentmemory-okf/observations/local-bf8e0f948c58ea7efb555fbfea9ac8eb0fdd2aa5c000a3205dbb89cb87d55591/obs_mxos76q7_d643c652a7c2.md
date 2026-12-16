---
type: Search
title: Search for voice and speech functionality
description: Searching codebase for voice, speech, and dictation related code
resource: agentmemory://observation/obs_mxos76q7_d643c652a7c2
tags: ["voice input", "speech recognition", "ISO-639-1 language catalog", "Rust settings implementation", "search"]
timestamp: 2026-12-15T14:12:59.983484+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

The agent performed a grep search to locate implementation details and tests related to voice and speech input. This identifies where voice configuration, language detection, and toggle keys are defined within the settings module.

## Facts
- Search targeted Rust files (.rs) in app/src for voice/speech/dictation and audio/mic/record/input keywords.
- Found relevant logic in app/src/settings/ai.rs regarding voice input toggles, ISO-639-1 language catalogs, and language settings.
- Found unit tests for voice input languages in app/src/settings/ai_tests.rs.

## Concepts
- voice input
- speech recognition
- ISO-639-1 language catalog
- Rust settings implementation

## Files
- `app/src/settings/ai.rs`
- `app/src/settings/ai_tests.rs`

_Importance: 4 · Confidence: 1_
