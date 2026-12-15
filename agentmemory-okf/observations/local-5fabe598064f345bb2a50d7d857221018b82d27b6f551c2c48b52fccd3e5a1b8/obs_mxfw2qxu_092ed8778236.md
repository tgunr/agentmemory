---
type: CommandRun
title: Investigate iii engine logging and process state
description: Searching configuration and inspecting active process file descriptors
resource: agentmemory://observation/obs_mxfw2qxu_092ed8778236
tags: ["process logging", "file descriptors", "CLI configuration", "iii engine", "commandrun"]
timestamp: 2026-12-09T08:51:35.778634+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 4
confidence: 1
---
# Summary

The user executed a compound command to check logging settings in the config file, verify iii CLI help documentation, and identify where the active iii process is writing its stdout/stderr. This helps locate the active log files for troubleshooting.

## Facts
- iii-config.yaml has logs_enabled: true and logs_console_output: false
- The running iii process is logging stdout to /private/tmp/agentmemory.stdout.log
- The running iii process is logging stderr to /private/tmp/agentmemory.stderr.log
- iii command line options include -c/--config and --use-default-config

## Concepts
- process logging
- file descriptors
- CLI configuration
- iii engine

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `/private/tmp/agentmemory.stdout.log`
- `/private/tmp/agentmemory.stderr.log`

_Importance: 4 · Confidence: 1_
