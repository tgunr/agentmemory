---
type: CommandRun
title: Found Hermes config files referencing quick_commands
description: Searched ~/.hermes for config.yaml files containing tq14, tq27, or quick_commands
resource: agentmemory://observation/obs_mta6hvkc_3dbae96e7f20
tags: ["config file search", "hermes profiles", "quick_commands", "commandrun"]
timestamp: 2026-08-26T14:17:51.369874+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

A terminal search was run to locate all Hermes configuration files under /Users/davec/.hermes that reference tq14, tq27, or quick_commands. The search returned 12 matching YAML config files across the main config, profile directories, and state snapshots. This identifies which Hermes configs contain the relevant command patterns for further investigation or modification.

## Facts
- Command: find ~/.hermes -name 'config.yaml' -o -name 'config.yml' | xargs grep -ln "tq14\|tq27\|quick_commands"
- 12 config files matched the search patterns
- Files include root config.yaml and profile configs for personal, develop, ranch, shop, default, ai, cc, ollama, and systems
- Two state-snapshot config files also matched
- Exit code was 0, no errors

## Concepts
- config file search
- hermes profiles
- quick_commands

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/state-snapshots/20260616-162211-pre-update/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/state-snapshots/20260615-094159-pre-update/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
