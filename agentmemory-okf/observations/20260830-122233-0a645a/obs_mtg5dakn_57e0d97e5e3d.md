---
type: CommandRun
title: Configure Hermes local LLM provider to llama.cpp
description: Remote edit of ~/.hermes/config.yaml on pve.local via SSH backup and edit_config.py
resource: agentmemory://observation/obs_mtg5dakn_57e0d97e5e3d
tags: ["Hermes agent config", "llama.cpp / llamacpp provider", "GGUF model quantization (Q4_K_M)", "SSH remote config editing", "commandrun"]
timestamp: 2026-08-30T18:32:54.979716+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 6
confidence: 1
---
# Summary

A remote configuration change was applied to the Hermes agent on pve.local, switching it from its previous provider to a local llama.cpp backend serving Qwen2.5-14B-Instruct quantized Q4_K_M. The config was backed up before modification and rewritten successfully, which is relevant for debugging local model routing and provider settings.

## Facts
- Command executed over SSH to host pve.local, backing up ~/.hermes/config.yaml to ~/.hermes/config.yaml.bak.localmodel.<epoch> before editing.
- ~/edit_config.py was run with the venv python at ~/.hermes/hermes-agent/venv/bin/python.
- Provider block set to "llamacpp".
- Model selector set to /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf served by llamacpp.
- Config file written to /home/davec/.hermes/config.yaml; exit code 0.

## Concepts
- Hermes agent config
- llama.cpp / llamacpp provider
- GGUF model quantization (Q4_K_M)
- SSH remote config editing

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
