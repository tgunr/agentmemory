---
type: discovery
title: Locating restore-hermes-desktop script and hermes-desktop scripts
description: Terminal lookup of ~/.hermes tooling layout succeeded with exit code 0
resource: agentmemory://observation/obs_mxmaj3aw_a06533b518d4
tags: ["Hermes desktop tooling", "symlink resolution", "shell utility discovery", "probe_gateway.py", "restore-local-build.sh", "discovery"]
timestamp: 2026-12-13T20:22:49.976627+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal lookup confirmed that restore-hermes-desktop is a symlink to restore-local-build.sh inside the hermes-desktop skills directory, and enumerated sibling scripts such as probe_gateway.py. This maps the local Hermes desktop tooling layout, clarifying where restore and gateway-probing logic actually live.

## Facts
- restore-hermes-desktop exists as a symlink at /Users/davec/.hermes/bin/restore-hermes-desktop pointing to /Users/davec/.hermes/skills/software-development/hermes-desktop/scripts/restore-local-build.sh
- The hermes-desktop scripts directory contains at least probe_gateway.py
- Command exit code was 0 with no error output

## Concepts
- Hermes desktop tooling
- symlink resolution
- shell utility discovery
- probe_gateway.py
- restore-local-build.sh

## Files
- `/Users/davec/.hermes/bin/restore-hermes-desktop`
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/scripts/restore-local-build.sh`
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/scripts/probe_gateway.py`

_Importance: 3 · Confidence: 1_
