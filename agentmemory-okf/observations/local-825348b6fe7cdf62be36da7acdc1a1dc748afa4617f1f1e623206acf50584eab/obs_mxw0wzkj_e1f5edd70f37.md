---
type: FileRead
title: Read tests/test_providers_plus.py (lines 1-125)
description: Vercel AI Gateway provider, live model catalogs, Ollama thinking off tests
resource: agentmemory://observation/obs_mxw0wzkj_e1f5edd70f37
tags: ["pytest fixture", "loopback HTTP mock server", "Vercel AI Gateway provider", "Ollama thinking off", "fileread"]
timestamp: 2026-12-20T15:51:23.923517+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

Read the first 125 lines of the test file covering Vercel AI Gateway provider, live model catalogs, and Ollama thinking-off behavior. Tests use fake loopback HTTP servers and an offline fixture that blocks non-loopback network access.

## Facts
- File path: tests/test_providers_plus.py
- Imports: asyncio, json, socket, threading, pytest, freefall.catalog, freefall.cli.main, freefall.config, freefall.providers, freefall.providers.base (Frame, Message, ProviderError, ToolSpec), freefall.providers.openai_compatible.is_ollama, freefall.providers.vercel.tool_call_line
- Constants: KEY (Vercel API key), OR_KEY (OpenRouter key), FRAME (jpeg Frame 320x200), CLICK (ToolSpec for click)
- offline fixture blocks non-loopback socket connections and DNS lookups via monkeypatch
- FakeServer class: loopback HTTP server with routes dict mapping (method, path) to callable, records all requests

## Concepts
- pytest fixture
- loopback HTTP mock server
- Vercel AI Gateway provider
- Ollama thinking off

## Files
- `tests/test_providers_plus.py`

_Importance: 2 · Confidence: 1_
