---
type: CommandRun
title: Disable Telegram Adapter and Streaming
description: Modifying hermes configuration via shell and python
resource: agentmemory://observation/obs_mxmwiekf_249dc4ba90f7
tags: ["configuration management", "yaml configuration", "feature flagging", "hermes config", "commandrun"]
timestamp: 2026-12-14T06:38:09.471933+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The user executed a script to disable the Telegram adapter in the Hermes configuration file. The operation was successful, and a subsequent grep revealed a lingering telegram streaming flag in the config.

## Facts
- Modified $HOME/.hermes/config.yaml to set platforms.telegram.enabled to false
- Verified configuration change via python yaml load
- Identified remaining telegram streaming flag at line 264 of config.yaml
- Current platform status: telegram: disabled, discord: disabled

## Concepts
- configuration management
- yaml configuration
- feature flagging
- hermes config

## Files
- `$HOME/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
