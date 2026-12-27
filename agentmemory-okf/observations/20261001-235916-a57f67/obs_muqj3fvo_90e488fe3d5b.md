---
type: Search
title: Found quick_commands config entry in Hermes config
description: Search of /Users/davec/.hermes/config.yaml found a quick_commands action block near line 881
resource: agentmemory://observation/obs_muqj3fvo_90e488fe3d5b
tags: ["YAML configuration", "quick_commands", "exec command", "Ollama model tags", "search"]
timestamp: 2026-10-02T05:34:34.019360+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

A filesystem search located the quick_commands section in the Hermes YAML config at line 881. The section defines an exec command that invokes a Python action script with a positional argument. Nearby entries identify an Ollama provider and two model tags.

## Facts
- Search used pattern ^quick_commands: on /Users/davec/.hermes/config.yaml with context 3, limit 10, and output_mode content.
- Report total_count was 7, with the key quick_commands appearing at line 881.
- quick_commands.action.command is python3 ~/.hermes/scripts/action.py "$1" and quick_commands.action.type is exec.
- Surrounding lines 878-880 list Ollama models sarah-lovely-caring-girlfriend:latest and DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937:latest, with name: Ollama at line 880.

## Concepts
- YAML configuration
- quick_commands
- exec command
- Ollama model tags

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
