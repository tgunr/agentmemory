---
type: CommandRun
title: Verify API key and gateway configuration
description: Checking environment variables and config.yaml settings
resource: agentmemory://observation/obs_mudtsc6o_f747cbf7b3a2
tags: ["environment variables", "gateway configuration", "config.yaml", "commandrun"]
timestamp: 2026-09-23T08:12:51.500684+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 4
confidence: 1
---
# Summary

The system verified that the BROWSER_USE_API_KEY is configured in the environment. It also audited the config.yaml file to confirm that most service providers are currently set to use a gateway.

## Facts
- BROWSER_USE_API_KEY is present in /Users/davec/.hermes/.env
- Multiple components in config.yaml have use_gateway set to true
- Gateway is enabled for cloud_provider, piper, scribe_v2, openai, and image_gen

## Concepts
- environment variables
- gateway configuration
- config.yaml

## Files
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
