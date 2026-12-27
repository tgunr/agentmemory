---
type: Search
title: Searched Hermes config for bluebubbles and platform settings
description: post_tool_call hook searched /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mtbl25vh_08ad3f0a83c7
tags: ["YAML configuration", "platform integration flags", "bluebubbles", "search"]
timestamp: 2026-08-27T13:53:18.649753+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 2
confidence: 1
---
# Summary

A post_tool_call hook ran search_files against the Hermes agent config at /Users/davec/.hermes/config.yaml using the pattern 1234|bluebubbles|localhost:1234. The search returned 7 matches, revealing that the bluebubbles and telegram platforms are both defined in the config with enabled set to false. This indicates bluebubbles integration is configured but currently disabled in the agent setup.

## Facts
- Tool: search_files, pattern: 1234|bluebubbles|localhost:1234, path: /Users/davec/.hermes/config.yaml
- Found 7 total matches in config.yaml
- Line 1134: platforms: section present
- Line 1135: bluebubbles platform configured with enabled: false
- Line 1137: telegram platform configured with enabled: false

## Concepts
- YAML configuration
- platform integration flags
- bluebubbles

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
