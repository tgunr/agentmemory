---
type: file_edit
title: Update Ollama profile base_url to port 8000
description: Patch replaced localhost:8080/v1 with localhost:8000/v1 in the Ollama config.
resource: agentmemory://observation/obs_mt92onql_6120d2dc72e3
tags: ["YAML configuration", "Ollama profile", "base_url endpoint", "localhost API port", "patch replace_all", "file_edit"]
timestamp: 2026-08-25T19:43:23.179434+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

A configuration patch updated the Ollama profile API endpoint from localhost port 8080 to localhost port 8000 across two sections. This likely aligns the profile with the active local model server. The edit succeeded and passed lint, though the file had only been partially read previously.

## Facts
- Patch used mode replace with replace_all true on /Users/davec/.hermes/profiles/ollama/config.yaml.
- The base_url value changed from http://localhost:8080/v1 to http://localhost:8000/v1.
- Two occurrences were updated, one under model and one under compression.
- Tool reported success true and lint status ok with empty output.
- Tool warned the file was previously read only with offset/limit pagination, so it should be re-read fully before overwriting.

## Concepts
- YAML configuration
- Ollama profile
- base_url endpoint
- localhost API port
- patch replace_all

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 5 · Confidence: 1_
