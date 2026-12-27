---
type: discovery
title: Configured API key names and local inference availability
description: Inspected ~/.hermes/.env key names and checked local model endpoints
resource: agentmemory://observation/obs_mxucnx74_a95f5b78ac78
tags: ["Ollama", "local inference", "environment configuration", "API keys", "discovery"]
timestamp: 2026-12-19T11:44:43.984761+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

The command enumerated configured API key names without exposing values, then verified local inference availability. Ollama is running and reachable on port 11434, while no service is listening on port 8000.

## Facts
- Environment key names found: ABACUS_API_KEY, BRAVE_API_KEY, BRAVE_SEARCH_API_KEY, BROWSER_USE_API_KEY, ELEVENLABS_API_KEY, FAL_KEY, GEMINI_API_KEY, KILO_API_KEY, KILOCODE_API_KEY, OPENAI_API_KEY, REDMINE_API_KEY, SUBQ_API_KEY, TERMINAL_SSH_KEY, TYPESAFE_API_KEY
- Ollama endpoint http://localhost:11434/api/tags returned HTTP 200
- Endpoint http://localhost:8000/v1/models returned HTTP 000 (unavailable)
- Ollama binary found at /usr/local/bin/ollama
- Ollama application support directory contains db.sqlite, db.sqlite-shm, and db.sqlite-wal

## Concepts
- Ollama
- local inference
- environment configuration
- API keys

## Files
- `/Users/davec/.hermes/.env`
- `~/Library/Application Support/Ollama`

_Importance: 3 · Confidence: 1_
