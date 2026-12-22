---
type: CommandRun
title: Inspected Hermes config.yaml browser and tools sections
description: python3 one-liner dumped YAML config sections as JSON
resource: agentmemory://observation/obs_mudtru38_abf0fa3133ec
tags: ["YAML configuration", "browser automation", "config.yaml", "commandrun"]
timestamp: 2026-09-23T08:12:28.050181+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 4
confidence: 1
---
# Summary

A Python one-liner loaded /Users/davec/.hermes/config.yaml and printed the browser and tools sections as JSON. The output reveals browser automation configuration including cloud provider settings, timeouts, and tool search parameters.

## Facts
- Config file path: /Users/davec/.hermes/config.yaml
- Browser settings: engine auto, cloud_provider browser-use, use_gateway true, dialog_policy must_respond, dialog_timeout_s 300, inactivity_timeout 120, command_timeout 30
- camofox sub-config: managed_persistence false, loopback_host_alias host.docker.internal, empty user_id and session_key
- tool_search settings: enabled auto, threshold_pct 10, search_default_limit 5, max_search_limit 20
- Command exit code 0, no error

## Concepts
- YAML configuration
- browser automation
- config.yaml

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
