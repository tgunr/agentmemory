---
type: CommandRun
title: Freefall self-test fails due to PIL _imaging import error
description: Terminal ran app self-test in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxi68co_e09462beca0b
tags: ["PIL _imaging import error", "macOS app self-test", "rm -rf recursive delete", "commandrun"]
timestamp: 2026-12-21T16:42:14.856045+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A terminal command executed the Freefall app's self-test suite after clearing a scratch directory with rm -rf. The test failed because PIL could not import the '_imaging' module, though the shell command itself exited with code 0. The recursive delete was flagged and auto-approved.

## Facts
- Command cleaned scratch dir with rm -rf then ran Freefall.app --self-test
- Test result JSON: ok=false, provider=Demo, provider_spec=fake:demo, port=49992
- Failure: ImportError: cannot import name '_imaging' from 'PIL'
- Brain executable: /Users/davec/Work/freefall/.venv/bin/python; bundle: /Users/davec/Work/freefall/app/build/Freefall.app
- Command real time 4.048s; tool duration 6321ms; shell exit code 0 despite test failure
- rm -rf flagged as recursive delete and auto-approved by smart approval

## Concepts
- PIL _imaging import error
- macOS app self-test
- rm -rf recursive delete

## Files
- `/Users/davec/Work/freefall/app/build/Freefall.app`
- `/Users/davec/Work/freefall/.venv/bin/python`

_Importance: 5 · Confidence: 1_
