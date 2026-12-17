---
type: Search
title: Search for Hermes configuration patterns
description: Scanning Python files for config paths and HERMES_HOME usage
resource: agentmemory://observation/obs_mt4mryj9_dfb7f36ae9bb
tags: ["configuration management", "environment variables", "YAML configuration", "profile management", "HERMES_HOME", "search"]
timestamp: 2026-08-22T17:06:58.578146+00:00
source: agentmemory
session_id: 20260822_103133_6ba7dd
importance: 5
confidence: 1
---
# Summary

Searched the codebase for references to configuration files and the HERMES_HOME environment variable. Discovered a pattern where the system uses a central config.yaml and profile-specific configurations located under the .hermes directory.

## Facts
- The primary configuration file is typically located at ~/.hermes/config.yaml
- Profiles are stored in ~/.hermes/profiles/{profile}/config.yaml
- The HERMES_HOME environment variable or Path.home() / ".hermes" is used to locate the root directory
- Multiple scripts interact with config.yaml, including classify, audit, and sync_profile_configs

## Concepts
- configuration management
- environment variables
- YAML configuration
- profile management
- HERMES_HOME

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/ollama-provider-troubleshooting/scripts/add-ollama-model-all-profiles.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_
