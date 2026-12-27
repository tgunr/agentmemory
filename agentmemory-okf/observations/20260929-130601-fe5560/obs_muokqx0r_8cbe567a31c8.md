---
type: CommandRun
title: Test run reveals stale gateway contract files
description: execute_code hook ran pytest suite in hermes-agent repo
resource: agentmemory://observation/obs_muokqx0r_8cbe567a31c8
tags: ["generated contract files", "contract testing", "code generation staleness check", "scripts/gen_gateway_contracts.py", "commandrun"]
timestamp: 2026-09-30T20:45:16.584651+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The post_tool_call execute_code hook ran a test suite in the hermes-agent repository. One contract test failed because generated gateway contract files are out of sync with their source, indicating the contract generation step needs to be re-run.

## Facts
- Ran scripts/run_tests.sh on tests/tui_gateway/contracts/ plus two session test files in /Users/davec/.hermes/hermes-agent
- tests/tui_gateway/contracts/test_generated.py::test_generated_files_are_current FAILED with AssertionError about stale generated contract files
- Stale files: apps/shared/src/gateway-contract.generated.ts and apps/shared/src/gateway-contract.openrpc.json
- Suggested remediation: run scripts/gen_gateway_contracts.py
- Result: 1 failed, 1 passed in 1.07s; command exit_code 0, duration 6.25s

## Concepts
- generated contract files
- contract testing
- code generation staleness check
- scripts/gen_gateway_contracts.py

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/contracts/test_generated.py`
- `/Users/davec/.hermes/hermes-agent/apps/shared/src/gateway-contract.generated.ts`
- `/Users/davec/.hermes/hermes-agent/apps/shared/src/gateway-contract.openrpc.json`

_Importance: 5 · Confidence: 1_
