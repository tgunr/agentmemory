---
type: CommandRun
title: Inspect Hermes gateway environment and configuration
description: Analyzing PID 8318 for working directory and configuration settings
resource: agentmemory://observation/obs_mxom1cb0_70ba9b996e48
tags: ["process environment inspection", "hermes gateway", "sys.modules inconsistency", "environment variables", "commandrun"]
timestamp: 2026-12-15T11:20:29.580131+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The agent executed diagnostic commands to identify the working directory and environment variables of the running Hermes process (PID 8318). The output revealed that the gateway might be in an inconsistent state due to a pending restart following a recent update.

## Facts
- Process PID 8318 has current working directory (CWD) at /Users/davec/.hermes
- Environment variable HERMES_HOME is set to /Users/davec/.hermes
- A warning exists indicating a previous `hermes update` did not restart gateways, potentially causing mixed sys.modules
- Hermes configuration uses docker_image: nousresearch/hermes-sandbox:desktop

## Concepts
- process environment inspection
- hermes gateway
- sys.modules inconsistency
- environment variables

## Files
- `/Users/davec/.hermes`

_Importance: 5 · Confidence: 1_
