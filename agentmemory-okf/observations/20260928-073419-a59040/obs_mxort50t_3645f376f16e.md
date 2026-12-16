---
type: CommandRun
title: Search for HuggingFace credentials
description: Scanning Hermes configuration files for HF_TOKEN
resource: agentmemory://observation/obs_mxort50t_3645f376f16e
tags: ["environment variables", "HuggingFace authentication", "HF_TOKEN", "commandrun"]
timestamp: 2026-12-15T14:02:04.589620+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The system executed a grep command to locate HuggingFace authentication tokens within the Hermes environment configuration. The search confirmed that credentials are stored in the .env and config.yaml files.

## Facts
- Found potential HF_TOKEN references in /Users/davec/.hermes/.env and /Users/davec/.hermes/config.yaml
- ~/.hermes/.env contains 2 instances of HF_TOKEN
- ~/.cache/huggingface contains directories: hub, modules, and stored_tokens

## Concepts
- environment variables
- HuggingFace authentication
- HF_TOKEN

## Files
- `~/.hermes/.env`
- `~/.hermes/config.yaml`
- `~/.cache/huggingface`

_Importance: 5 · Confidence: 1_
