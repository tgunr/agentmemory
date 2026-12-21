---
type: Search
title: Search config.yaml for turboquant model switch patterns
description: Searched /Users/davec/.hermes/config.yaml for tq08|tq14|tq27
resource: agentmemory://observation/obs_mta083ip_c489f7e4e4ba
tags: ["Hermes configuration", "turboquant model switching", "shell exec commands", "search"]
timestamp: 2026-08-26T11:22:17.422427+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 3
confidence: 1
---
# Summary

Searched the Hermes configuration file for turboquant model switch patterns tq08, tq14, and tq27. Found configuration entries defining exec commands that invoke tq_switch.sh with model numbers 8, 14, and 27, indicating Hermes is configured to switch between different TurboQuant MLX model variants.

## Facts
- Pattern tq08|tq14|tq27 matched 13 times in /Users/davec/.hermes/config.yaml
- tq14 entry at line 665 runs tq_switch.sh 14
- tq27 entry at line 668 runs tq_switch.sh 27
- tq08 entry at line 674 runs tq_switch.sh 8

## Concepts
- Hermes configuration
- turboquant model switching
- shell exec commands

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
