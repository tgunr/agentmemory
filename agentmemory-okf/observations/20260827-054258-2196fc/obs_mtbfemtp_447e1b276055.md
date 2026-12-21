---
type: CommandRun
title: Checked Hermes provider API key env vars across configs
description: Inspected ~/.hermes/config.yaml and ~/.hermes/profiles/*/config.yaml for ${} api_key references and .env presence
resource: agentmemory://observation/obs_mtbfemtp_447e1b276055
tags: ["Hermes agent configuration", "provider profiles", "environment variable substitution", "dotenv", "API key management", "commandrun"]
timestamp: 2026-08-27T11:15:02.735047+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 4
confidence: 1
---
# Summary

A diagnostic script inspected Hermes provider configurations and the local .env file to verify that newly introduced API key placeholders resolve. KILOCODE_API_KEY exists in .env, but the other keys do not, and the hyphenated variable names in config.yaml likely differ from the underscore names checked. This indicates a possible key-name mismatch that could break provider authentication for those profiles.

## Facts
- Script scanned ~/.hermes/config.yaml plus sorted ~/.hermes/profiles/*/config.yaml and printed every provider api_key value starting with ${}.
- Provider keys checked for .env presence: KILOCODE_API_KEY present=True (empty=False); APPLE_FM_API_KEY, LLAMACPP_API_KEY, TURBOQUANT_API_KEY, OLLAMA_LAUNCH_API_KEY all present=False.
- Config placeholders use hyphens: ${APPLE-FM_API_KEY}, ${LLAMACPP_API_KEY}, ${KILOCODE_API_KEY}, ${TURBOQUANT_API_KEY}, ${OLLAMA-LAUNCH_API_KEY}, which do not match the underscore-style names the check script looked up (APPLE_FM_API_KEY etc.).
- GLOBAL config defines providers apple-fm, llamacpp, kilocode, turboquant; profiles ai, cc, default, develop, ollama, personal, ranch, shop, systems each define apple-fm/llamacpp, with turboquant in default, develop, ollama, personal, ranch, shop, and systems; ollama-launch appears only in the ai profile.
- Command exited 0 with no error.

## Concepts
- Hermes agent configuration
- provider profiles
- environment variable substitution
- dotenv
- API key management

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
