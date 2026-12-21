---
type: Observation
title: Ollama management skill: context windows and model configuration
description: Loaded skill documenting Hermes Agent Ollama context setup and troubleshooting
resource: agentmemory://observation/obs_mti6vuij_b7706b3d2874
tags: ["Ollama context window", "Modelfile", "num_ctx", "Hermes Agent profile config", "model capabilities", "tools capability", "API metadata", "provider mismatch", "observation"]
timestamp: 2026-09-01T04:50:52.600932+00:00
source: agentmemory
session_id: 20260831_232740_5f9d43
importance: 3
confidence: 1
---
# Summary

Loaded the ollama-management skill for Hermes Agent, covering how to raise Ollama context windows with custom Modelfiles and why Hermes may still reject models due to metadata, capability, or provider configuration issues. The guidance includes setting model.context_length, disabling model discovery, verifying tools capability, and avoiding deletion of base models.

## Facts
- Hermes Agent requires at least 64,000 tokens of context; models reporting less, such as qwen3:4B at 40,960, fail to initialize.
- Context limits split into architectural maximum and Ollama configuration limit; num_ctx often defaults to 4K or 40K.
- Create a Modelfile with FROM <base_model> and PARAMETER num_ctx 131072, then run ollama create <new_model> -f <path_to_modelfile>.
- If Hermes still rejects the variant, set model.context_length to the desired value such as 131072 in the profile config.yaml and set providers.ollama-launch.discover_models to false to avoid stale API metadata.
- Do not delete the base model used in FROM because Ollama layers are shared and deleting the base breaks derived models.
- Ollama /api/tags or /v1/models may report internal context_length instead of num_ctx, so Hermes model.context_length must override this.
- Models need tools capability; check curl http://127.0.0.1:11434/api/tags and verify capabilities includes tools; missing tools can cause 400/404 errors even if the model exists.
- Logs showing Credential pool provider mismatch: pool=X, agent=Y mean auth.json active_provider differs from config.yaml; diagnose with hermes -p <profile> auth list.
- With model_catalog.enabled or discover_models true, the picker may substitute names such as qwen3:1.7b to qwen3/1.7b; set discover_models false to use explicit model names.
- Verify with hermes -p <profile> config get model.context_length and curl -s http://127.0.0.1:11434/api/show -d '{"name": "<model_name>"}' | jq '.parameters.num_ctx'.

## Concepts
- Ollama context window
- Modelfile
- num_ctx
- Hermes Agent profile config
- model capabilities
- tools capability
- API metadata
- provider mismatch
- model catalog discovery

_Importance: 3 · Confidence: 1_
