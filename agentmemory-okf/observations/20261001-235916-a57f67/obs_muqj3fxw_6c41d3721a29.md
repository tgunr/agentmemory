---
type: Search
title: Search for quick_commands in config.yaml files
description: Searched /Users/davec/.hermes/profiles for pattern ^quick_commands: in config.yaml files
resource: agentmemory://observation/obs_muqj3fxw_6c41d3721a29
tags: ["config file search", "quick_commands configuration", "profile directory structure", "search"]
timestamp: 2026-10-02T05:34:34.099110+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A file search was performed across the Hermes profiles directory to locate all config.yaml files containing quick_commands definitions. The search returned 50 matches across five profile directories (systems, shop, ollama, cc, ranch), including both active configs and numerous timestamped backups. Some sensitive path information was redacted in the output.

## Facts
- Tool: search_files with glob **/config.yaml and pattern ^quick_commands:
- Search path: /Users/davec/.hermes/profiles
- Total count: 50 matches found
- Matches span multiple profile directories: systems, shop, ollama, cc, ranch
- Line numbers range from approximately 528 to 604 across different files
- Some file paths contain [REDACTED_SECRET] placeholders
- Results include backup files (.bak, .good timestamps) and active config.yaml files
- Output was truncated after showing ~40 of 50 matches

## Concepts
- config file search
- quick_commands configuration
- profile directory structure

## Files
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`

_Importance: 4 · Confidence: 1_
