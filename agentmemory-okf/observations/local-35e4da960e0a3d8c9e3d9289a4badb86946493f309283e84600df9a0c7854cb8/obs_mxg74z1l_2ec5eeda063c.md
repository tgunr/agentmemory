---
type: CommandRun
title: himalaya envelope list command failed
description: Attempted to list envelopes with an invalid 'date' argument
resource: agentmemory://observation/obs_mxg74z1l_2ec5eeda063c
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-12-09T14:01:15.369713+00:00
source: agentmemory
session_id: local-35e4da960e0a3d8c9e3d9289a4badb86946493f309283e84600df9a0c7854cb8
importance: 3
confidence: 1
---
# Summary

The attempt to filter envelopes by date using the 'date' positional argument failed because the 'himalaya' CLI does not recognize it. The user needs to check the correct flag or syntax for date filtering in the himalaya CLI.

## Facts
- Command used: himalaya envelope list --account default --page-size 100 date 2026-12-09
- Error: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
