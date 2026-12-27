---
type: CommandRun
title: Inspected Hermes config fallback_providers and max_in_progress
description: Grep of ~/.hermes/config.yaml lines 297-301 and 335
resource: agentmemory://observation/obs_mxudu84i_ff0496eb6a6c
tags: ["Hermes CLI configuration", "fallback_providers", "max_in_progress", "config.yaml", "commandrun"]
timestamp: 2026-12-19T12:17:37.698826+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 1
confidence: 1
---
# Summary

A quick terminal grep was used to check the fallback provider chain and concurrency limit in the Hermes configuration. The output confirms two fallback providers (subq then kilocode) and that only one task runs in progress at a time.

## Facts
- grep run from cwd /home/davec/.hermes exited 0 with no errors
- config.yaml line 297 defines fallback_providers
- First fallback provider: provider "subq" with model "subq-savant-latest" (lines 298-299)
- Second fallback provider: provider "kilocode" with model "kilo-auto/efficient" (lines 300-301)
- max_in_progress is set to 1 at line 335

## Concepts
- Hermes CLI configuration
- fallback_providers
- max_in_progress
- config.yaml

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 1 · Confidence: 1_
