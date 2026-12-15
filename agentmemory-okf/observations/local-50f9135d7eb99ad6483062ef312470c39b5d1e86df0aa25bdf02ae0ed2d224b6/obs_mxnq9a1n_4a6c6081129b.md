---
type: FileRead
title: Read Hermes Configuration
description: Inspecting /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mxnq9a1n_4a6c6081129b
tags: ["agent configuration", "LLM orchestration", "YAML configuration", "fileread"]
timestamp: 2026-12-14T20:30:52.187301+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 3
confidence: 1
---
# Summary

The system read the local Hermes configuration file to understand the agent's operational parameters, including model providers, timeouts, and personality settings. This provides context on the environment's capabilities and constraints.

## Facts
- config_version is 59
- agent settings include api_max_retries: 3 and reasoning_effort: high
- personalities defined: hype, kawaii, surfer
- various auxiliary models/providers configured, primarily using kilocode provider and subquadratic/subq-savant-1.4 models
- context_length is set to 262144

## Concepts
- agent configuration
- LLM orchestration
- YAML configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
