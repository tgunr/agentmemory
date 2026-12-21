---
type: CommandRun
title: Regenerate gateway contracts and run contract tests
description: Executed contract generation script and pytest under pyenv Python 3.13.2
resource: agentmemory://observation/obs_munylmu5_54be0dc9ce10
tags: ["gateway contract generation", "TypeScript codegen", "OpenRPC schema", "pytest generated contract test", "pyenv Python 3.13.2", "commandrun"]
timestamp: 2026-09-30T10:25:18.554538+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 6
confidence: 1
---
# Summary

The agent regenerated the shared gateway contract artifacts from source and confirmed they are current by running the generated-contract test suite. Both generated TypeScript and OpenAPI/RPC files were written successfully and the tests passed, indicating the checked-in contract matches the generator output.

## Facts
- Ran cd ~/.hermes/hermes-agent with PYENV_VERSION=3.13.2 and pyenv exec python3 scripts/gen_gateway_contracts.py
- Generated apps/shared/src/gateway-contract.generated.ts and apps/shared/src/gateway-contract.openrpc.json
- Ran pytest tests/tui_gateway/contracts/test_generated.py -q and got 2 passed in 1.76s
- Command exited with code 0; no errors or stale-contract failures detected

## Concepts
- gateway contract generation
- TypeScript codegen
- OpenRPC schema
- pytest generated contract test
- pyenv Python 3.13.2

## Files
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-contract.openrpc.json`
- `scripts/gen_gateway_contracts.py`
- `tests/tui_gateway/contracts/test_generated.py`

_Importance: 6 · Confidence: 1_
