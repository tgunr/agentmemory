---
type: CommandRun
title: AgentMemory env config and compression retry log check
description: Grep'd agentmemory env files and latest compose log to verify config and LLM compression health
resource: agentmemory://observation/obs_mxud25qb_6d6af36f2e9e
tags: ["agentmemory", "LLM compression retry", "environment configuration", "Docker Compose logs", "commandrun"]
timestamp: 2026-12-19T11:55:48.227747+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command inspected agentmemory environment variables and its latest Docker Compose log to check configuration and LLM-based compression health. The data dir is consistently /home/davec/data/agentmemory, but the log reveals observations repeatedly retained for compression retry, suggesting LLM compression is stalling or failing despite no clear auth/connection errors in the sampled lines.

## Facts
- AGENTMEMORY_DATA_DIR=/home/davec/data/agentmemory is set in both /home/davec/.agentmemory/.env (line 127) and /opt/mcp/agentmemory/agentmemory.env (line 3)
- AGENTMEMORY_URL is set in /opt/mcp/agentmemory/agentmemory.env (line 2) to a localhost endpoint; credential portion masked as *** in output
- Active agentmemory log: /home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/agentmemory.log
- Log shows repeated "Observation retained for compression retry" warnings for obs_mty0alu7_4c9f4eef89ce (cron_4146a8cc1cca_20260912_013015) and obs_mttihm7l_cc48858eeda9 (cron_4146a8cc1cca_20260908_220010)
- Observations obs_mxud1wrb_b44ac8919338, obs_mxud22yi_d71d3d0dd5d0, and obs_mxud238e_1087b33a4d19 were captured with compress=llm from local sessions local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b and local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755, each then retained for compression retry
- No explicit ECONNREFUSED/401/provider error lines appeared in the last 8 matching log entries

## Concepts
- agentmemory
- LLM compression retry
- environment configuration
- Docker Compose logs

## Files
- `/home/davec/.agentmemory/.env`
- `/opt/mcp/agentmemory/agentmemory.env`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/agentmemory.log`

_Importance: 4 · Confidence: 1_
