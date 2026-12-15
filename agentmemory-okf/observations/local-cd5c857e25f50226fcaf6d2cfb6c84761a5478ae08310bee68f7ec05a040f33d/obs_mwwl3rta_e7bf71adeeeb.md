---
type: Search
title: Search ProjectIdParams and RPC dispatch logic
description: Investigating parameter contracts and request handling
resource: agentmemory://observation/obs_mwwl3rta_e7bf71adeeeb
tags: ["RPC dispatch", "parameter validation", "contract-based programming", "Python inheritance", "search"]
timestamp: 2026-11-25T20:36:50.446781+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user searched for the definition of ProjectIdParams and inspected the RPC dispatch logic to understand how request parameters are validated against contracts. This reveals how the system handles method dispatching and error reporting for invalid parameters.

## Facts
- ProjectIdParams is defined in tui_gateway/contracts/projects_pets.py on line 64.
- ProjectIdParams inherits from ProfileParams and contains an 'id: str' field.
- tui_gateway/rpc_dispatch.py contains _handle_admitted_request which performs contract validation.
- Validation involves _contracts.validate_params(contract, params) and error code 4000 for parameter problems.

## Concepts
- RPC dispatch
- parameter validation
- contract-based programming
- Python inheritance

## Files
- `tui_gateway/contracts/projects_pets.py`
- `tui_gateway/rpc_dispatch.py`

_Importance: 5 · Confidence: 1_
