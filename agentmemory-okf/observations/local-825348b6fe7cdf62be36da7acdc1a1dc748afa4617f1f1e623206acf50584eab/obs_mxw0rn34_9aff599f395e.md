---
type: FileRead
title: Read src/freefall/config.py first 200 lines
description: Ran sed via terminal in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxw0rn34_9aff599f395e
tags: ["configuration management", "TOML config", "environment variables", "API key handling", "CWD config trust", "fileread"]
timestamp: 2026-12-20T15:47:14.464537+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

Read the first 200 lines of freefall's config module to understand its configuration architecture. The file reveals a TOML + environment + CLI override system with strict trust boundaries around working-directory config files, and a vendor-to-env-var mapping for API keys that avoids storing secrets on disk.

## Facts
- File path: /Users/davec/Work/freefall/src/freefall/config.py
- Command: sed -n '1,200p' src/freefall/config.py
- Command succeeded: status ok, is_error false, duration_ms 92
- Config lookup order: defaults, ~/.config/freefall/config.toml, ./freefall.toml, environment (FREEFALL_*), CLI flags
- CWD config (./freefall.toml) is untrusted: cannot set keys, endpoints, or safety settings
- API keys are never stored in config; config only names the env var that holds each key
- DEFAULT_KEY_ENVS maps vendors (openai, anthropic, gemini, ollama, dexter, etc.) to env var names
- DEFAULT_BASE_URLS maps vendors to base URLs, including localhost Ollama/LM Studio/vLLM and whisper-local at 127.0.0.1:8178
- MAX_CONFIG_BYTES = 1048576 (1 MiB cap on config file read)
- CONFIG_PATHS = [~/.config/freefall/config.toml, Path("freefall.toml")]

## Concepts
- configuration management
- TOML config
- environment variables
- API key handling
- CWD config trust

## Files
- `/Users/davec/Work/freefall/src/freefall/config.py`

_Importance: 4 · Confidence: 1_
