---
type: CommandRun
title: Searched .hermes for Mixture of Agents references
description: Python script scanned ~/.hermes text files for moa/mixture of agents keywords
resource: agentmemory://observation/obs_mtk489v9_4752f68c1bee
tags: ["Mixture of Agents", "multi-agent", "Hermes Agent configuration", "commandrun"]
timestamp: 2026-09-02T13:12:05.859832+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 3
confidence: 1
---
# Summary

Ran a Python search across ~/.hermes to find Mixture of Agents (MOA) references. The scan hit models_dev_cache.json and several request_dump session files, but matches appear to be "multi-agent" tags rather than dedicated MOA implementations, suggesting no active MOA setup exists in the config.

## Facts
- Searched /Users/davec/.hermes for keywords: moa, mixture of agents, MixtureOfAgents
- Skipped node_modules, venv, .git, and cache/terminal-output directories
- Found /Users/davec/.hermes/models_dev_cache.json containing hpc-ai model config
- Found multiple session request_dump JSON files tagged with "multi-agent"
- No direct moa or MixtureOfAgents implementation files were identified in results

## Concepts
- Mixture of Agents
- multi-agent
- Hermes Agent configuration

## Files
- `/Users/davec/.hermes/models_dev_cache.json`
- `/Users/davec/.hermes/sessions/request_dump_20260826_083100_7fa449_20260826_090834_009943.json`
- `/Users/davec/.hermes/sessions/request_dump_20260611_155108_9f3fe5_20260611_160553_471464.json`

_Importance: 3 · Confidence: 1_
