---
type: CommandRun
title: Inspected Hermes YAML configs across profiles
description: python3 script dumped external_dirs and mcp_servers keys for GLOBAL and 9 profile configs
resource: agentmemory://observation/obs_mtbec9bw_0fc1cb1f86fe
tags: ["Hermes config", "MCP servers", "YAML configuration", "external_dirs", "commandrun"]
timestamp: 2026-08-27T10:45:12.307488+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 4
confidence: 1
---
# Summary

A diagnostic Python script was executed to introspect the Hermes configuration layer, printing external skill directories and registered MCP server names for the global config and every profile. The output reveals profile-specific MCP server sets and external_dirs values, useful for understanding which capabilities are enabled per context and identifying inconsistencies such as mixed path styles and duplicate dir entries.

## Facts
- Command ran python3 to read ~/.hermes/config.yaml and ~/.hermes/profiles/*/config.yaml using yaml.safe_load
- 10 configs inspected: GLOBAL, ai, cc, default, develop, ollama, personal, ranch, shop, systems
- GLOBAL mcp_servers has 24 keys including cloudflare, hugging_face, paypal; default has only 2 (agentmemory, cloudflare)
- external_dirs is ['/Users/davec/sources/hermes-knowledge/skills'] in most profiles; GLOBAL and default use '~/sources/hermes-knowledge/skills'
- ranch and systems list two external_dirs (absolute + tilde path)
- systems profile uniquely includes 'linear' MCP server; develop and personal uniquely include 'BetterTouchTool'
- Exit code 0, no errors

## Concepts
- Hermes config
- MCP servers
- YAML configuration
- external_dirs

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
