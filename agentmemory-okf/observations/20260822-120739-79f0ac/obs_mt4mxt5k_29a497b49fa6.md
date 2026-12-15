---
type: CommandRun
title: Verify CONFIG_PATH resolution with HERMES_HOME
description: Testing environment variable override for apply_classify configuration
resource: agentmemory://observation/obs_mt4mxt5k_29a497b49fa6
tags: ["environment variable override", "configuration management", "path resolution", "commandrun"]
timestamp: 2026-08-22T17:11:31.540234+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 5
confidence: 1
---
# Summary

The user executed a test to confirm that the 'apply_classify' module correctly respects the HERMES_HOME environment variable when determining the location of its configuration file. The test confirms that the CONFIG_PATH is dynamically updated based on the provided profile directory.

## Facts
- Setting HERMES_HOME to ~/.hermes/profiles/develop correctly sets CONFIG_PATH to /Users/davec/.hermes/profiles/develop/config.yaml
- The config file exists at the resolved path
- The default path behavior matches the develop profile path in this specific test case

## Concepts
- environment variable override
- configuration management
- path resolution

## Files
- `~/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
