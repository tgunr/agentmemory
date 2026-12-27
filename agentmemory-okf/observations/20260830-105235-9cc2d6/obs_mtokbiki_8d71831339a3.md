---
type: CommandRun
title: Retrieved /classify quick_command config from Hermes config
description: Read /Users/davec/.hermes/config.yaml to inspect the classify quick command definition
resource: agentmemory://observation/obs_mtokbiki_8d71831339a3
tags: ["Hermes quick_commands config", "YAML configuration", "/classify command", "commandrun"]
timestamp: 2026-09-05T15:53:35.672991+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A terminal command was run to dump the /classify quick_command configuration from the Hermes config file. The config shows the command executes a Python script at ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py with an argument, using type exec. This reveals how the /classify slash command is wired in the Hermes agent setup.

## Facts
- The classify quick_command is defined under quick_commands.classify in /Users/davec/.hermes/config.yaml
- command: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1"
- type: exec
- The config was dumped via a python3 one-liner using yaml.safe_load

## Concepts
- Hermes quick_commands config
- YAML configuration
- /classify command

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
