---
type: CommandRun
title: Attempt to set Hermes model provider to llamacpp
description: Remote SSH edit of /home/davec/.hermes/config.yaml failed before writing because ruamel.yaml was missing
resource: agentmemory://observation/obs_mtkc6m3m_3d7b9ba76909
tags: ["YAML configuration editing", "ruamel.yaml", "SSH remote command execution", "Hermes agent configuration", "model provider configuration", "llamacpp API endpoint", "fallback_providers", "commandrun"]
timestamp: 2026-09-02T16:54:45.343069+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local attempted to rewrite /home/davec/.hermes/config.yaml to use a llamacpp provider and remove fallback_providers. The script aborted before writing because ruamel.yaml was not installed, and the validation check also failed due quoting, leaving the original config visible in the output.

## Facts
- Command ran over SSH to pve.local and targeted /home/davec/.hermes/config.yaml.
- Intended Python script used ruamel.yaml to set model.provider to llamacpp and replace providers with only a llamacpp entry using api http://127.0.0.1:9091/v1, api_key not-needed, default_model and models [/home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf], discover_models false, and name llamacpp.
- Script also intended to delete top-level fallback_providers.
- Execution failed with ModuleNotFoundError: No module named 'ruamel', so the config was not modified by that script.
- The subsequent YAML validation command failed with a SyntaxError because the inline Python lost its quoting around the path and YAML OK string.
- The displayed config head still showed model.provider custom:llamacpp, model.default and providers.llamacpp.default_model set to /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf, providers.llamacpp.api http://127.0.0.1:9091/v1, providers.llamacpp.discover_models false, and fallback_providers containing opencode-free/hy3-free.
- Other displayed settings included toolsets hermes-cli and agent max_turns 150, gateway_timeout 1800, restart_drain_timeout 180, api_max_retries 3, service_tier empty, and tool_use_enforcement auto.
- Command exit code was 0 because the final sed display succeeded despite earlier errors.

## Concepts
- YAML configuration editing
- ruamel.yaml
- SSH remote command execution
- Hermes agent configuration
- model provider configuration
- llamacpp API endpoint
- fallback_providers

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf`

_Importance: 5 · Confidence: 1_
