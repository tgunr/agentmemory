---
type: CommandRun
title: Locate Hermes home directory
description: Executing python command to retrieve hermes_home via hermes_constants
resource: agentmemory://observation/obs_ms5z93bf_9ef164e9c163
tags: ["hermes agent", "environment configuration", "hermes_constants", "commandrun"]
timestamp: 2026-07-29T11:04:17.154952+00:00
source: agentmemory
session_id: 20260728_172854_00df48
importance: 4
confidence: 0.9
---
# Summary

The agent executed a python command to programmatically determine the Hermes home directory. This establishes the base path for configuration and profile data used by the hermes agent.

## Facts
- The function get_hermes_home() returns the system path for the hermes profile
- Hermes home directory is located at /Users/davec/.hermes/profiles/develop

## Concepts
- hermes agent
- environment configuration
- hermes_constants

## Files
- `/Users/davec/.hermes/profiles/develop`

_Importance: 4 · Confidence: 0.9_
