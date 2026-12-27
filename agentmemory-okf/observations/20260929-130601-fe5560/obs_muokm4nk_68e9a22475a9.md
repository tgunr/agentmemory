---
type: CommandRun
title: Test failure: PromptSubmitResult contract violation on bang command
description: Ran pytest on tests/tui_gateway/test_bang_gateway.py via subprocess
resource: agentmemory://observation/obs_muokm4nk_68e9a22475a9
tags: ["pydantic validation error", "contract violation", "extra_forbidden", "TUI gateway testing", "commandrun"]
timestamp: 2026-09-30T20:41:33.197391+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A pytest run for the bang gateway test suite failed because the 'prompt.submit' contract result included unexpected fields 'bang' and 'exit_code' that pydantic rejects as extra_forbidden. The ContractViolation was raised in the registry's check_result after RPC dispatch handled an admitted request. This indicates the response payload does not match the expected PromptSubmitResult schema.

## Facts
- Test test_bang_command_runs_and_emits_synthetic_turn failed with ContractViolation
- Error: PromptSubmitResult has extra_forbidden validation errors for fields 'bang' (bool=True) and 'exit_code' (int=0)
- Failure occurred in tui_gateway/contracts/registry.py line 124 during check_result
- Contract violation triggered at tui_gateway/rpc_dispatch.py line 41 in _handle_admitted_request
- Test stopped after 1 failure in 0.88s; subprocess exit code 0

## Concepts
- pydantic validation error
- contract violation
- extra_forbidden
- TUI gateway testing

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_bang_gateway.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/registry.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/rpc_dispatch.py`

_Importance: 5 · Confidence: 1_
