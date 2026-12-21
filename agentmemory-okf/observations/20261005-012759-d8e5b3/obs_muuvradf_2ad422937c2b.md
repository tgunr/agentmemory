---
type: CommandRun
title: Verified Ollama API reachable and router live-check code
description: curl /api/tags returned 200 with 100 models; router.py uses OLLAMA_API default localhost:11434
resource: agentmemory://observation/obs_muuvradf_2ad422937c2b
tags: ["Ollama API", "/api/tags endpoint", "model routing", "model selection 模型路由", "environment variable configuration", "commandrun"]
timestamp: 2026-10-05T06:40:06.719325+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

The Ollama service was confirmed live on localhost:11434, serving 100 models via the /api/tags endpoint. Inspection of router.py shows it resolves the Ollama base URL from the OLLAMA_API environment variable with a localhost default and overlays live /api/tags metadata for model selection, confirming the router integrates directly with the running Ollama instance.

## Facts
- curl -s -m 8 http://127.0.0.1:11434/api/tags returned http=200 size=44506
- /tmp/tags.json parsed to 100 models
- Sample models include nimble:latest, gemma3:latest, deepseek-coder-v2:16b, codestral:latest, deepseek-r1:32b, gpt-oss:latest
- router.py line 52: DEFAULT_OLLAMA_API = os.environ.get("OLLAMA_API", "http://localhost:11434")
- router.py line 193/198: fetches {model_name: metadata} from Ollama /api/tags via urllib.request.urlopen
- router.py line 288: ollama-launch handled by live /api/tags overlay

## Concepts
- Ollama API
- /api/tags endpoint
- model routing
- model selection 模型路由
- environment variable configuration

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `/tmp/tags.json`

_Importance: 5 · Confidence: 1_
