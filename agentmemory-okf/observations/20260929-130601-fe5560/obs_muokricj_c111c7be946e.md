---
type: CommandRun
title: Generated gateway contracts via script
description: Ran scripts/gen_gateway_contracts.py in hermes-agent project
resource: agentmemory://observation/obs_muokricj_c111c7be946e
tags: ["code generation", "gateway contracts", "OpenRPC", "Python virtual environment", "commandrun"]
timestamp: 2026-09-30T20:45:44.223911+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Ran the gateway contract generation script using the project's dedicated Python virtual environment. The script successfully generated two output files in apps/shared/src: a TypeScript contract file and an OpenRPC JSON file. No errors were reported.

## Facts
- Executed /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b/venv/bin/python scripts/gen_gateway_contracts.py in /Users/davec/.hermes/hermes-agent
- Script wrote apps/shared/src/gateway-contract.generated.ts
- Script wrote apps/shared/src/gateway-contract.openrpc.json
- Command completed with exit code 0 in 0.9 seconds

## Concepts
- code generation
- gateway contracts
- OpenRPC
- Python virtual environment

## Files
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-contract.openrpc.json`
- `scripts/gen_gateway_contracts.py`

_Importance: 5 · Confidence: 1_
