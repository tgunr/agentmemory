---
type: FileRead
title: Read Hermes configuration
description: Inspecting /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mx78mkvr_0b2121b5e6d4
tags: ["agent configuration", "YAML configuration", "model provider settings", "fileread"]
timestamp: 2026-12-03T07:33:00.855056+00:00
source: agentmemory
session_id: local-ad9a66dea868eed9510319c6fa54fcc2577022116e13bc5ebe6757ff9a64afe3
importance: 3
confidence: 1
---
# Summary

The agent read the local Hermes configuration file to understand the environment settings, available model providers, and agent personalities. This provides context on the operational constraints and capabilities of the current session.

## Facts
- Config version is 54
- Agent settings include api_max_retries: 3 and reasoning_effort: medium
- Includes personality profiles: hype, kawaii, and surfer
- Defines various auxiliary service models (compression, mcp, review, etc.) using kilocode providers

## Concepts
- agent configuration
- YAML configuration
- model provider settings

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
