---
type: Error
title: Terminal tool usage error
description: Incorrect parameter passed to terminal tool
resource: agentmemory://observation/obs_mttayz4c_e197f02626f4
tags: ["terminal tool usage", "parameter mismatch", "error"]
timestamp: 2026-09-08T23:30:44.938254+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_183038
importance: 2
confidence: 1
---
# Summary

The tool call failed because the agent provided a 'code' argument instead of a 'command' argument to the terminal tool. This resulted in a parameter mismatch error.

## Facts
- The agent attempted to use the 'terminal' tool with a 'code' parameter.
- The terminal tool expects a 'command' parameter for shell commands.
- The agent intended to check 'himalaya' installation and triage status.

## Concepts
- terminal tool usage
- parameter mismatch

_Importance: 2 · Confidence: 1_
