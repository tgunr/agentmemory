---
type: Observation
title: Listed Hermes agent profile directories
description: Ran ls -la ~/.hermes/profiles/ to inspect the agent configuration profile layout
resource: agentmemory://observation/obs_mtaiti9s_d67e91d52dc0
tags: ["Hermes agent profiles", "CLI profile configuration management", "directory inspection", "observation"]
timestamp: 2026-08-26T20:02:49.405839+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 2
confidence: 1
---
# Summary

The agent inspected the Hermes profile directory to understand the available configuration profiles. The listing shows a multi-profile setup with several active profiles recently modified, which is relevant for locating per-profile configuration or environment files.

## Facts
- Command exited with code 0 and no error output
- The directory ~/.hermes/profiles/ contains 9 profile directories: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- All profile directories are owned by user davec (staff group) and have restrictive permissions (drwx------)
- Directory modification timestamps range from Aug 4 14:48 for the parent to Aug 26 15:02 for the parent directory, with profile directories modified around Aug 26 14:43-14:59

## Concepts
- Hermes agent profiles
- CLI profile configuration management
- directory inspection

## Files
- `~/.hermes/profiles/`
- `~/.hermes/profiles/ai`
- `~/.hermes/profiles/cc`
- `~/.hermes/profiles/default`
- `~/.hermes/profiles/develop`
- `~/.hermes/profiles/ollama`
- `~/.hermes/profiles/personal`
- `~/.hermes/profiles/ranch`
- `~/.hermes/profiles/shop`
- `~/.hermes/profiles/systems`

_Importance: 2 · Confidence: 1_
