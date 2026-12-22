---
type: CommandRun
title: Inspected Hermes config and fallback providers
description: Ran sed on ~/.hermes/config.yaml and hermes fallback list
resource: agentmemory://observation/obs_mxudiv1g_f4ac83ec7f3f
tags: ["Hermes agent configuration", "fallback providers", "LLM provider failover", "commandrun"]
timestamp: 2026-12-19T12:08:47.524152+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 4
confidence: 1
---
# Summary

The agent inspected its Hermes configuration by printing a section of config.yaml and querying the fallback provider list. The output confirms a primary model served through kilocode with a single subq-based fallback, plus various TUI, gateway, and image generation settings. This matters for understanding model routing and failover behavior in the Hermes agent setup.

## Facts
- Command read lines 290-324 of ~/.hermes/config.yaml and listed Hermes fallback providers via the hermes CLI.
- config.yaml fallback_providers lists provider subq with model subq-savant-latest (appears twice).
- Primary model: subquadratic/subq-savant-1.4 via kilocode; fallback chain has 1 entry: subq-savant-latest via subq.
- Gateway settings: media_delivery_allow_dirs is empty, trust_recent_files true with 600s window, strict false.
- image_gen provider is fal; human_delay mode is 'off'; hooks_auto_accept is false.
- Command completed with exit code 0 and no error.

## Concepts
- Hermes agent configuration
- fallback providers
- LLM provider failover

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
