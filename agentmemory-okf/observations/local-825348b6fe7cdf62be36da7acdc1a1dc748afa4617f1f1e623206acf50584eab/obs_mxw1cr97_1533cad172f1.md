---
type: CommandRun
title: Freefall self-test executed successfully via terminal
description: Ran Freefall.app --self-test in /Users/davec/Work/freefall with cleared Python env vars
resource: agentmemory://observation/obs_mxw1cr97_1533cad172f1
tags: ["application self-test / smoke test", "macOS app bundle execution", "environment variable isolation", "commandrun"]
timestamp: 2026-12-20T16:03:39.643257+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Executed Freefall's self-test binary in test mode using a clean environment (PYTHONPATH/VIRTUAL_ENV/CONDA_PREFIX unset). The self-test completed successfully with ok=true in 0.3 seconds, ran in Demo/fake:demo provider mode on port 51605, and exited cleanly with no lingering process. This validates the app bundle's self-test path without posting real data.

## Facts
- Command: app/build/Freefall.app/Contents/MacOS/Freefall --self-test /tmp/ff-selftest2
- Exit code: 0, error: null, duration: 4232ms
- Self-test result: ok=true, provider=Demo, provider_spec=fake:demo
- Test metadata: planned_steps=5, port=51605, seconds=0.3, bundle=/Users/davec/Work/freefall/app/build/Freefall.app
- disclosure_gate_held=true, disclosure_accepted_at_start=false
- pgrep after test returned no running Freefall processes

## Concepts
- application self-test / smoke test
- macOS app bundle execution
- environment variable isolation

## Files
- `/Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall`
- `/tmp/ff-selftest2`

_Importance: 5 · Confidence: 1_
