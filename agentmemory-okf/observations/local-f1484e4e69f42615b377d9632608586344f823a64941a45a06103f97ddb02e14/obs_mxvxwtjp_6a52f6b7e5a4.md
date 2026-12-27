---
type: CommandRun
title: Inspected agentmemory wrapper and secret/env references
description: SSH to 10.1.2.1 queried wrapper script and env files
resource: agentmemory://observation/obs_mxvxwtjp_6a52f6b7e5a4
tags: ["AgentMemory wrapper", "environment configuration", "proxy URL", "secret redaction", "commandrun"]
timestamp: 2026-12-20T14:27:17.268352+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The remote command displayed the agentmemory startup wrapper and searched env/config files for AGENTMEMORY_SECRET and AGENTMEMORY_URL references. It confirms the proxy URL, data directory, service ports, and that a secret is configured without exposing its value.

## Facts
- Wrapper loads /home/davec/.agentmemory/.env and sets AGENTMEMORY_URL=http://192.168.88.2:3111
- Wrapper exports AGENTMEMORY_FORCE_PROXY=1 and AGENTMEMORY_DATA_DIR=/home/davec/agentmemory
- iii-engine listens on TCP 3111 and agentmemory service listens on TCP 3113
- Wrapper execs node /home/davec/agentmemory/dist/standalone.mjs for the MCP server
- AGENTMEMORY_SECRET is defined at line 129 in .env and filtered compose env; actual value redacted
- worker-compose.yaml line 74 references AGENTMEMORY secret configuration without exposing its value
- Backup env files and compose env contain the same commented URL/proxy lines and secret entry

## Concepts
- AgentMemory wrapper
- environment configuration
- proxy URL
- secret redaction

## Files
- `/home/davec/.agentmemory/agentmemory-wrapper.sh`
- `/home/davec/.agentmemory/.env`
- `/home/davec/.agentmemory/.env.bak-20261219-013254`
- `/home/davec/.agentmemory/.env.bak-20261219-055034`
- `/home/davec/data/agentmemory/compose/.agentmemory-filtered.env`
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`

_Importance: 4 · Confidence: 1_
