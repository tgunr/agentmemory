---
type: CommandRun
title: Patched Hermes LLM config on pve.local to switch model and API port
description: SSH to pve.local, backed up ~/.hermes/config.yaml, then applied sed replacements
resource: agentmemory://observation/obs_mtk4wlzi_ce127d0a7e27
tags: ["LLM model configuration", "config.yaml editing", "sed in-place patch", "model downgrade 14b to 7b", "API endpoint port change", "commandrun"]
timestamp: 2026-09-02T13:31:01.324079+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local backed up the Hermes config and patched ~/.hermes/config.yaml to downgrade the default model from Qwen2.5-14B to Qwen2.5-7B (split across 2 files), switch the llamacpp API endpoint from port 8080 to 9091, and remove the context_length setting. The patched config was verified by printing its first 20 lines, showing the new model path, API URL, and absent context_length. This reconfigures which local LLM instance Hermes routes to.

## Facts
- Host: pve.local; config path: ~/.hermes/config.yaml
- Backup created: config.yaml.bak.<YYYYMMDD-HHMMSS> before editing
- Model path changed from qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf to qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf (default, default_model, and models entry)
- API URL changed from http://127.0.0.1:8080/v1 to http://127.0.0.1:9091/v1
- context_length: 131072 line removed from config
- Provider remained custom:llamacpp (the sed for it was a no-op)
- Verification output confirmed all changes applied; exit code 0

## Concepts
- LLM model configuration
- config.yaml editing
- sed in-place patch
- model downgrade 14b to 7b
- API endpoint port change

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
