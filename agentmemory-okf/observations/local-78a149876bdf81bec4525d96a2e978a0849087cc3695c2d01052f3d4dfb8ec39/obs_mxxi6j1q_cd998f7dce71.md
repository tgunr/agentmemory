---
type: CommandRun
title: Freefall app self-test passed successfully
description: Ran Freefall.app --self-test in /Users/davec/Work/freefall; ok=true, demo done
resource: agentmemory://observation/obs_mxxi6j1q_cd998f7dce71
tags: ["application self-test", "macOS app bundle execution", "cache scratch directory cleanup", "commandrun"]
timestamp: 2026-12-21T16:42:28.718712+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

A terminal command cleaned the self-test scratch directory and executed the Freefall macOS app self-test. The test completed successfully with ok=true, demo status done, using the venv Python as the brain executable and the fake:demo provider spec in 0.8 seconds. This verifies the application bundle runs correctly in the development environment.

## Facts
- Command: rm -rf scratch dir, then env -u PYTHONPATH app/build/Freefall.app/Contents/MacOS/Freefall --self-test /Users/davec/.hermes/profiles/develop/cache/scratch/selftest-dir
- Output: brain_executable=/Users/davec/Work/freefall/.venv/bin/python, demo=done, ok=true, provider_spec=fake:demo, seconds=0.8
- Exit code 0, duration 6064ms, no error
- Command was flagged for recursive delete and auto-approved by smart approval
- Task ID: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39

## Concepts
- application self-test
- macOS app bundle execution
- cache scratch directory cleanup

## Files
- `/Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall`
- `/Users/davec/.hermes/profiles/develop/cache/scratch/selftest-dir`

_Importance: 4 · Confidence: 1_
