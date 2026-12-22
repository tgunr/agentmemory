---
type: CommandRun
title: Extracted agentmemory-okf-mirror cron job definition
description: Read /Users/davec/.hermes/cron/jobs.json for job ID 9dfd463ca7d0
resource: agentmemory://observation/obs_mu70p2m4_e3ee43f28fe2
tags: ["cron job configuration", "AgentMemory mirror", "LLM model provider configuration", "launchctl service management", "commandrun"]
timestamp: 2026-09-18T13:51:53.208112+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

A terminal command read the Hermes cron jobs JSON and printed the entry around job ID 9dfd463ca7d0. The entry defines the agentmemory-okf-mirror job, which executes the mirror-okf.sh shell script and reports its result, using the Hermes-3 405b model from Nous. This reveals the automated OKF mirroring mechanism and its failure handling via the AgentMemory REST service on port 3111.

## Facts
- Job id: 9dfd463ca7d0
- Job name: agentmemory-okf-mirror
- Prompt runs: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh and reports stdout verbatim
- Expected outputs: COMMITTED_AND_PUSHED, COMMITTED_LOCAL_ONLY, NO_CHANGES, PARENT_POINTER_BUMPED, EXPORT_FAILED, BRIDGE_FAILED
- Model: nousresearch/hermes-3-llama-3.1-405b:free, provider: Nous
- Errors EXPORT_FAILED/BRIDGE_FAILED suggest restarting launchctl com.github.agentmemory.plist

## Concepts
- cron job configuration
- AgentMemory mirror
- LLM model provider configuration
- launchctl service management

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 4 · Confidence: 1_
