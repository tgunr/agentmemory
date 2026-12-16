---
type: CommandRun
title: Inspect kilo CLI arguments
description: Checking available model and agent configurations
resource: agentmemory://observation/obs_mujtheck_b41a314a95ad
tags: ["CLI arguments", "LLM model provider", "reasoning effort", "kilo CLI", "commandrun"]
timestamp: 2026-09-27T12:50:58.144981+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

The user ran a grep command on the 'kilo run --help' output to identify configuration flags for models and agents. This identifies how to specify LLM providers and reasoning variants via the CLI.

## Facts
- The --model flag expects a string in the format provider/model
- The --agent flag specifies the agent to use
- The --variant flag allows selecting model reasoning effort (e.g., high, max, minimal)

## Concepts
- CLI arguments
- LLM model provider
- reasoning effort
- kilo CLI

_Importance: 3 · Confidence: 1_
