---
type: Observation
title: Ollama provider troubleshooting skill loaded for Hermes
description: Skill ollama-provider-troubleshooting v1.0.0 explains model-not-found errors and config fixes
resource: agentmemory://observation/obs_mrwrpht9_d53d65f427f2
tags: ["Ollama provider configuration", "Hermes agent config", "model catalog normalization", "model naming conventions (model:tag vs provider/model)", "/model slash command", "tool calling", "context window requirements", "observation"]
timestamp: 2026-07-23T00:23:09.830370+00:00
source: agentmemory
session_id: 20260717_072856_eb99fe
importance: 6
confidence: 1
---
# Summary

Loaded the ollama-provider-troubleshooting skill to fix Hermes failing to find Ollama models after switching to qwen3:1.7b and llama3.2:3b. The skill identifies colon-to-slash model catalog normalization and model-level base_url/api_key overrides as the root causes, and gives config commands plus a required providers.ollama-launch section so the /model command keeps listing Ollama models. It also lists locally downloaded models that meet Hermes' 65K+ context and tool-calling requirements, and flags small-context models to avoid.

## Facts
- Hermes reports "model not found" for Ollama models like qwen3:1.7b and llama3.2:3b because model catalog normalization converts the colon in model:tag to a slash (OpenRouter-style provider/model), which Ollama does not recognize.
- Root causes: model_catalog.enabled defaults to true and performs the normalization; model-level base_url and api_key override provider settings when set.
- Quick fix commands: hermes config set model_catalog.enabled false; hermes config set model.base_url ""; hermes config set model.api_key ""; hermes config set model.provider ollama-launch; hermes config set model.default qwen3:1.7b; then restart via /reset (CLI) or /restart (gateway).
- providers.ollama-launch in ~/.hermes/config.yaml must contain api: http://127.0.0.1:11434/v1, name: Ollama, and a models list of 65K+ context models with tool support.
- Removing the providers section breaks the /model slash command: model.provider custom with model.base_url works for inference but /model shows no models unless providers.ollama-launch.models is populated; use /model <name> provider:kilocode for Kilo Gateway models.
- Naming conventions: Ollama uses model:tag (qwen3:1.7b, llama3.2:3b), OpenRouter uses provider/model (openai/gpt-4o-mini), Kilo Gateway uses provider/model (kilo-auto/balanced).
- Fast models meeting 65K+ context and tool-calling requirements include qwen3:1.7b (1.4 GB), qwen3:4B (2.5 GB), qwen3:latest (5.2 GB), qwen3:14b (9.8 GB), llama3.2:3b and llama3.2:latest (2.0 GB), llama3.1:latest (4.7 GB), deepseek-r1:latest, deepcoder:latest, gpt-oss:latest, ministral-3 variants (3b/14b/latest), and devstral:latest.
- Models to avoid due to insufficient context: gemma3:270m (~32K), phi3:mini (32K and no tools), stable-code:3b-code-q4_0 (~32K).

## Concepts
- Ollama provider configuration
- Hermes agent config
- model catalog normalization
- model naming conventions (model:tag vs provider/model)
- /model slash command
- tool calling
- context window requirements

## Files
- `autonomous-ai-agents/ollama-provider-troubleshooting/SKILL.md`
- `/Users/davec/.hermes/profiles/ollama/skills/autonomous-ai-agents/ollama-provider-troubleshooting/SKILL.md`
- `/Users/davec/.hermes/profiles/ollama/skills/autonomous-ai-agents/ollama-provider-troubleshooting/references/git-tracking.md`

_Importance: 6 · Confidence: 1_
