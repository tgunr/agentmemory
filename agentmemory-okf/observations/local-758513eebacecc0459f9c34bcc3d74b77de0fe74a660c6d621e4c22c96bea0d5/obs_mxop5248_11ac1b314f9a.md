---
type: FileRead
title: Read Hermes Profile Configuration
description: Inspecting /Users/davec/.hermes/profiles/free/config.yaml
resource: agentmemory://observation/obs_mxop5248_11ac1b314f9a
tags: ["agent configuration", "YAML configuration", "model orchestration", "personality prompting", "fileread"]
timestamp: 2026-12-15T12:47:21.848563+00:00
source: agentmemory
session_id: local-758513eebacecc0459f9c34bcc3d74b77de0fe74a660c6d621e4c22c96bea0d5
importance: 3
confidence: 1
---
# Summary

The agent read the local Hermes profile configuration file to understand the environment settings, available AI models, and agent personalities. This provides context on the capabilities and constraints of the current execution environment.

## Facts
- config_version is 59
- agent settings include max_turns: 100 and reasoning_effort: high
- personalities defined: hype, kawaii, surfer
- auxiliary models include subquadratic/subq-savant-1.4 for curator, kanban_decomposer, mcp, profile_describer, review, triage_specifier, and vision
- compression model is kilo-auto/small

## Concepts
- agent configuration
- YAML configuration
- model orchestration
- personality prompting

## Files
- `/Users/davec/.hermes/profiles/free/config.yaml`

_Importance: 3 · Confidence: 1_
