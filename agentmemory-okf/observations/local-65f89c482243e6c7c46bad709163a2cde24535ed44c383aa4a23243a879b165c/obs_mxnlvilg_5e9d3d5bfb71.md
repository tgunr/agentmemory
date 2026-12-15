---
type: CommandRun
title: Environment Discovery: Kilo and Hermes Skills
description: Checking for binary existence and skill directory contents
resource: agentmemory://observation/obs_mxnlvilg_5e9d3d5bfb71
tags: ["environment discovery", "CLI tools", "Hermes skills", "vLLM", "commandrun"]
timestamp: 2026-12-14T18:28:11.620334+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 3
confidence: 1
---
# Summary

The agent performed environment reconnaissance to locate specific binaries (kilo, kilocode) and inspect the Hermes skills directory. This helps establish the available tooling and specialized skill sets within the local environment.

## Facts
- kilo and kilocode are located in /Users/davec/.local/bin/
- Hermes skills directory contains various specialized modules like agent-memory-infrastructure and autonomous-ai-agents
- GPU-related skill references are located in the .archive/vllm/ directory
- ollama-switch.sh contains references to 'kilo'

## Concepts
- environment discovery
- CLI tools
- Hermes skills
- vLLM

## Files
- `/Users/davec/.local/bin/kilo`
- `/Users/davec/.local/bin/kilocode`
- `/Users/davec/.hermes/skills`
- `/Users/davec/.hermes/scripts/ollama-switch.sh`

_Importance: 3 · Confidence: 1_
