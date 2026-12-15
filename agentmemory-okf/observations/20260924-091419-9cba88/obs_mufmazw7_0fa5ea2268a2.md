---
type: discovery
title: Hermes Configuration Inspection
description: Retrieving system environment and agent settings
resource: agentmemory://observation/obs_mufmazw7_0fa5ea2268a2
tags: ["LLM configuration", "Context compression", "SSH terminal backend", "Local LLM serving", "discovery"]
timestamp: 2026-09-24T14:18:57.461158+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 5
confidence: 1
---
# Summary

The user inspected the Hermes agent configuration to understand the local LLM setup, context compression parameters, and SSH terminal connectivity. This provides the operational constraints for the agent's reasoning and memory capabilities.

## Facts
- Config file location: /Users/davec/.hermes/config.yaml
- Default Model: Qwen3.5-0.8B-BF16 via llamacpp at http://127.0.0.1:8081/v1
- Context Compression: Enabled with 256,000 token cap and 20% target ratio
- Terminal Backend: SSH to 192.168.88.7 user davec
- Vision Model override: stepfun/step-3.7-flash:free via kilocode

## Concepts
- LLM configuration
- Context compression
- SSH terminal backend
- Local LLM serving

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/.env`

_Importance: 5 · Confidence: 1_
