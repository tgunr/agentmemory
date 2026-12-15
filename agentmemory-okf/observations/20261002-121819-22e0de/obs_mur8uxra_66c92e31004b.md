---
type: CommandRun
title: Verify Hermes profile configuration and paths
description: Inspecting agent.max_turns and config paths for default and worker profiles
resource: agentmemory://observation/obs_mur8uxra_66c92e31004b
tags: ["Hermes profile configuration", "configuration inheritance", "environment profiles", "commandrun"]
timestamp: 2026-10-02T17:35:47.298646+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 5
confidence: 1
---
# Summary

The command compared configuration values and file locations between the 'default' and 'worker' Hermes profiles. It revealed that the worker profile is missing the agent.max_turns setting and uses a profile-specific directory, whereas the default profile uses the root config.yaml.

## Facts
- Default profile has agent.max_turns set to 60
- Worker profile has agent.max_turns set to null
- Worker profile config path: /Users/davec/.hermes/profiles/worker/config.yaml
- Default profile config path: /Users/davec/.hermes/config.yaml

## Concepts
- Hermes profile configuration
- configuration inheritance
- environment profiles

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
