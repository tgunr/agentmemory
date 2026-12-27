---
type: CommandRun
title: freefall-client --help lists CLI subcommands
description: Ran built client at /Users/davec/Work/freefall/app/build/freefall-client --help; exit 0
resource: agentmemory://observation/obs_mxxh6naz_2c712bab603e
tags: ["CLI subcommands", "accessibility tree", "overlay UI states", "app automation client", "commandrun"]
timestamp: 2026-12-21T16:14:34.619148+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

The agent inspected the built freefall-client binary's help to discover its CLI surface before further work. This establishes the available automation commands (connect, act, ax, locate, read, elements, overlay-demo, draw-shots, doctor, update) relevant to driving or debugging the app.

## Facts
- Binary usage: freefall-client <command> [options]
- Subcommands: connect (stream to brain and execute commands), act (run command lines locally, no brain), ax (print app accessibility tree), locate (print element center in frame pixels), read (print element value), elements (print element table sent by client; act on it by id), overlay-demo (show overlay states: companion, bubble, pill, ink), draw-shots (render every drawing over FixtureApp offscreen to PNG files), doctor (check permissions and displays), update (check/download/install/rollback update)
- Command exited 0 with no error; output truncated at 50 lines via head

## Concepts
- CLI subcommands
- accessibility tree
- overlay UI states
- app automation client

## Files
- `/Users/davec/Work/freefall/app/build/freefall-client`

_Importance: 3 · Confidence: 1_
