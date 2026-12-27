---
type: CommandRun
title: SSH config inspection reveals hermes timeout and model provider settings
description: pve.local ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mtkasa6c_bc8ae953b925
tags: ["SSH remote execution", "YAML config inspection", "LLM model provider configuration", "timeout configuration", "commandrun"]
timestamp: 2026-09-02T16:15:37.089941+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

An SSH command was run against pve.local to inspect ~/.hermes/config.yaml for timeout-related configuration and model/provider settings. The output reveals extensive timeout configuration across multiple sections including gateway, clarify, dialog, and title generation timeouts, plus the model provider is set to custom:llamacpp pointing to a Qwen2.5-7B GGUF model file.

## Facts
- Command executed via SSH on pve.local with 10s timeout
- ~/.hermes/config.yaml contains timeout settings at lines 16, 17, 26, 27, 75, 101, 102, 110, 177-270
- gateway_timeout: 1800s, restart_drain_timeout: 180s, gateway_timeout_warning: 900s, clarify_timeout: 600s
- inactivity_timeout: 120s, command_timeout: 30s, dialog_timeout_s: 300s
- Model provider configured as custom:llamacpp with default model at /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- providers section follows model config but output was truncated

## Concepts
- SSH remote execution
- YAML config inspection
- LLM model provider configuration
- timeout configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
