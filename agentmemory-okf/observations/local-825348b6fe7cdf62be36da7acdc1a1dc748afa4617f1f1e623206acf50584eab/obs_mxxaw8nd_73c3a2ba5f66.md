---
type: CommandRun
title: Inspected freefall config.py provider keys and security model
description: Ran sed on src/freefall/config.py lines 40-120 and 280-330 in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxaw8nd_73c3a2ba5f66
tags: ["configuration security model", "API key environment variable mapping", "trusted vs untrusted config keys", "fichero de configuración y modelo de seguridad", "commandrun"]
timestamp: 2026-12-21T13:18:31.369287+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Read sections of src/freefall/config.py to understand how provider API keys, base URLs, and environment variables are mapped, and how the project enforces a security boundary between trusted user/explicit configs and untrusted configs that ride along with cloned repositories. The output reveals the allowed/denied key set for untrusted configs and the 1MB config size cap.

## Facts
- Tool: terminal; task_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab; status ok, duration 106ms
- API key env mappings shown: ollama->OLLAMA_API_KEY, deepgram->DEEPGRAM_API_KEY, typesafe->TYPESAFE_API_KEY, dashscope->DASHSCOPE_API_KEY, dexter->FREEFALL_DEXTER_KEY
- DEFAULT_BASE_URLS includes openai, anthropic, gemini, openrouter, deepseek, vercel, kilo, ollama (localhost:11434/v1), lmstudio (localhost:1234/v1), vllm (localhost:8000/v1), openai-compatible, whisper-local (127.0.0.1:8178/v1)
- FREEFALL_ENVS maps FREEFALL_POINTER, FREEFALL_DEXTER_URL, FREEFALL_POINTER_GUARD_BOX, FREEFALL_DEXTER_ALLOW_CLEARTEXT to config keys
- MAX_CONFIG_BYTES = 1024 * 1024 (1MB cap)
- CONFIG_PATHS: ~/.config/freefall/config.toml and ./freefall.toml
- CWD_CONFIG_UNTRUSTED frozenset restricts repo-riding config files from changing provider, stt, live_provider, grounder, codex_bin, key envs, risk settings, and logging destinations

## Concepts
- configuration security model
- API key environment variable mapping
- trusted vs untrusted config keys
- fichero de configuración y modelo de seguridad

## Files
- `src/freefall/config.py`

_Importance: 5 · Confidence: 1_
