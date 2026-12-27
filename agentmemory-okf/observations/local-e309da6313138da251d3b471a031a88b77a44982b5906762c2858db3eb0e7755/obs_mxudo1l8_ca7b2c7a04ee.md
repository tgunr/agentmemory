---
type: CommandRun
title: Inspect Hermes CLI fallback model configuration
description: Ran hermes fallback list and grepped ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mxudo1l8_ca7b2c7a04ee
tags: ["Hermes CLI", "LLM fallback providers", "model configuration", "kilocode provider", "subquadratic model", "commandrun"]
timestamp: 2026-12-19T12:12:49.292791+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Hermes AI agent CLI configuration and fallback model list. The hermes model subcommand requires an interactive terminal and could not run non-interactively, but hermes fallback list succeeded showing subquadratic/subq-savant-1.4 as the primary model with kilo-auto fallbacks, and grep of ~/.hermes/config.yaml confirmed kilocode provider configuration across multiple agent sections with model-specific timeouts.

## Facts
- Terminal command exported PATH to $HOME/.hermes/bin and ran hermes CLI subcommands
- hermes -p default model failed non-interactively: requires an interactive terminal
- hermes -p default fallback list shows Primary: subquadratic/subq-savant-1.4 via custom:kilocode
- Fallback chain: 1. subq-savant-latest via subq, 2. kilo-auto/efficient via kilocode
- ~/.hermes/config.yaml grep shows provider: kilocode and model: subquadratic/subq-savant-1.4 across curator, kanban_decomposer, and other sections
- Other configured models include kilo-auto/small (mcp, 30s timeout) and kilo-auto/free (session_search 45s, skills_hub, tts_audio_tags)
- Command completed with exit code 0 in 14315 ms, no error

## Concepts
- Hermes CLI
- LLM fallback providers
- model configuration
- kilocode provider
- subquadratic model

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
