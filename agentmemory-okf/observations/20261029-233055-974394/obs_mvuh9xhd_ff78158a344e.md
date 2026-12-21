---
type: Error
title: Gateway contract test fails: generated files stale
description: test_generated_files_are_current asserts committed artefacts match regeneration
resource: agentmemory://observation/obs_mvuh9xhd_ff78158a344e
tags: ["generated contract files", "OpenRPC schema", "pytest", "code generation drift", "gateway contracts", "契约生成文件", "error"]
timestamp: 2026-10-30T04:34:24.574930+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

The gateway contract test suite failed because the committed generated artefacts no longer match an in-memory regeneration of the contracts. The fix is to re-run scripts/gen_gateway_contracts.py and commit the updated TypeScript and OpenRPC JSON files. Note the pipeline masked the true non-zero exit code.

## Facts
- Command run: cd /Users/davec/.hermes/hermes-agent && .venv/bin/python -m pytest tests/tui_gateway/contracts -q
- Result: 1 failed, 3 passed in 1.10s
- Failing test: tests/tui_gateway/contracts/test_generated.py::test_generated_files_are_current (line 33)
- Stale files: apps/shared/src/gateway-contract.generated.ts and apps/shared/src/gateway-contract.openrpc.json
- Test compares committed files byte-for-byte against gen.render_all() from scripts/gen_gateway_contracts.py
- Remedy per assertion message: run scripts/gen_gateway_contracts.py to regenerate
- Reported exit_code 0 is from the piped tail, not pytest; the actual test run failed

## Concepts
- generated contract files
- OpenRPC schema
- pytest
- code generation drift
- gateway contracts
- 契约生成文件

## Files
- `tests/tui_gateway/contracts/test_generated.py`
- `scripts/gen_gateway_contracts.py`
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-contract.openrpc.json`

_Importance: 4 · Confidence: 1_
