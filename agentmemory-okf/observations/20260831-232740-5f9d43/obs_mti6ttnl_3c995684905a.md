---
type: file_edit
title: Replace infinite wait with fallback in start-ollama.sh
description: Ollama startup no longer blocks forever when /Volumes/AI is unmounted
resource: agentmemory://observation/obs_mti6ttnl_3c995684905a
tags: ["Ollama model path configuration", "shell script fallback logic", "external volume mount handling", "startup race / blocking wait", "file_edit"]
timestamp: 2026-09-01T04:49:18.172140+00:00
source: agentmemory
session_id: 20260831_232740_5f9d43
importance: 5
confidence: 1
---
# Summary

The Ollama startup script previously spun in an unbounded sleep loop waiting for the external /Volumes/AI volume, which would block indefinitely on machines where the volume is not mounted. It now detects volume availability and falls back to the local /Users/davec/.ollama/models directory (creating it if needed) while emitting a warning, keeping the external-volume preference intact when present.

## Facts
- File /Users/davec/.ollama/start-ollama.sh was patched; lint skipped (no linter for .sh files).
- Old logic: while loop sleeping 1s until /Volumes/AI/ollama/.ollama/models/blobs exists — could hang forever.
- New logic: if /Volumes/AI/ollama/.ollama/models/blobs exists, set OLLAMA_MODELS_PATH=/Volumes/AI/ollama/.ollama/models; otherwise echo WARN and use /Users/davec/.ollama/models with mkdir -p.
- Comment notes /Volumes/AI is LOCAL APFS on mini.local.
- Script exports OLLAMA_DEBUG=0, OLLAMA_HOST=http://0.0.0.0:11434, OLLAMA_KEEP_ALIVE=24h (was 15m to avoid cold-load stall over /Volumes/AI mount).
- OLLAMA_MODELS_PATH is exported later in the script ("Set the models path" section unchanged).

## Concepts
- Ollama model path configuration
- shell script fallback logic
- external volume mount handling
- startup race / blocking wait

## Files
- `/Users/davec/.ollama/start-ollama.sh`

_Importance: 5 · Confidence: 1_
