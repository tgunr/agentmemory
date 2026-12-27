---
type: file_edit
title: Patch /pu alias to forward $@ instead of "$1"
description: ~/.hermes/profiles/cc/config.yaml pu command now passes all args
resource: agentmemory://observation/obs_mtd9raoi_8fe2a29f4643
tags: ["shell argument forwarding", "config patch", "hermes profile", "file_edit"]
timestamp: 2026-08-28T18:12:28.239469+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

A Python script edited the Hermes profile config to update the `pu` alias. It now forwards `$@` instead of only `$1`, so optional flags pass through to projects.py use. The edit was anchored and verified successfully.

## Facts
- Backed up config.yaml to /tmp/config.yaml.bak-<timestamp> before editing
- Changed `pu` exec command from `projects.py use "$1"` to `projects.py use $@`
- Purpose: revert earlier --no-cd removal and make flags optional by forwarding all arguments
- Verified lines 642-645 show the new command followed by hooks_auto_accept: false
- Patch asserted anchor presence before replacing to avoid partial edits

## Concepts
- shell argument forwarding
- config patch
- hermes profile

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_
