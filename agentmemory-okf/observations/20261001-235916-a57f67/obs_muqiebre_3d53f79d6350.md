---
type: CommandRun
title: Hermes config updated: compression threshold and max turns
description: Terminal command backed up config and set two Hermes options
resource: agentmemory://observation/obs_muqiebre_3d53f79d6350
tags: ["Hermes CLI configuration", "compression threshold tuning", "agent max turns limit", "commandrun"]
timestamp: 2026-10-02T05:15:02.277796+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A terminal command created a timestamped backup of the Hermes config file, then updated compression.threshold to 0.5 and agent.max_turns to 60 using the hermes CLI. Both changes were applied successfully to /Users/davec/.hermes/config.yaml.

## Facts
- Created timestamped backup of ~/.hermes/config.yaml in /tmp/
- Set compression.threshold = 0.5 in /Users/davec/.hermes/config.yaml
- Set agent.max_turns = 60 in /Users/davec/.hermes/config.yaml
- Command completed with exit code 0

## Concepts
- Hermes CLI configuration
- compression threshold tuning
- agent max turns limit

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
