---
type: CommandRun
title: Verified hermes project remove-folder behavior and set-primary validation
description: Tested CLI commands on project "demo" with folders /tmp/demo-repo and /tmp/demo-real
resource: agentmemory://observation/obs_mxyhkzm0_9cace4df0f98
tags: ["hermes CLI project management", "primary folder auto-promotion", "set-primary validation", "project folder lifecycle", "commandrun"]
timestamp: 2026-12-22T09:13:29.928452+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 6
confidence: 1
---
# Summary

A sequence of hermes project CLI commands was run to verify folder removal and primary assignment behavior. Removing the primary folder automatically promoted the remaining folder, and removing the final folder left the project empty. Setting a primary to a path that is not a registered folder fails fast with exit code 1 and an actionable error.

## Facts
- Project "demo" has id p_d1d3889a and initially showed primary /tmp/demo-repo with folder /tmp/demo-real (real).
- Removing the primary folder /tmp/demo-repo succeeded and auto-promoted /tmp/demo-real to the new primary.
- Removing the last folder /tmp/demo-real succeeded, leaving the project with no primary and no folders listed.
- Running "hermes project set-primary demo /tmp/nope" on an absent path failed with exit=1 and the message: project: '/tmp/nope' is not a folder of demo; add it first with `hermes project add-folder`.
- All commands used HERMES_HOME=/Users/davec/.hermes/profiles/develop/cache/scratch/proj-demo.QdCu2k.

## Concepts
- hermes CLI project management
- primary folder auto-promotion
- set-primary validation
- project folder lifecycle

## Files
- `/tmp/demo-repo`
- `/tmp/demo-real`

_Importance: 6 · Confidence: 1_
