---
type: CommandRun
title: Found MINIMUM_CONTEXT_LENGTH constant definition
description: Searched Hermes agent Python files for context length config
resource: agentmemory://observation/obs_muqid67b_edca2836336a
tags: ["model metadata configuration", "context length constant", "Python module constant definition", "commandrun"]
timestamp: 2026-10-02T05:14:08.420635+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

A terminal grep command searched Python files in the Hermes agent directory for the MINIMUM_CONTEXT_LENGTH constant and found it defined as 64_000 on line 272 of agent/model_metadata.py. This identifies the minimum context length threshold used in model metadata configuration.

## Facts
- MINIMUM_CONTEXT_LENGTH = 64_000 defined in agent/model_metadata.py at line 272
- Search performed in ~/.hermes/hermes-agent/agent/*.py via grep
- Command exited successfully with exit code 0

## Concepts
- model metadata configuration
- context length constant
- Python module constant definition

## Files
- `~/.hermes/hermes-agent/agent/model_metadata.py`

_Importance: 2 · Confidence: 1_
