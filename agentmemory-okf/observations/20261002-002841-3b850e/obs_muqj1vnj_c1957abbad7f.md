---
type: CommandRun
title: CRUD probe test: 26 passed, 1 failed on bare-string deletion reset
description: Ran probe_c1_crud.py against imgtagplus-fork workspace
resource: agentmemory://observation/obs_muqj1vnj_c1957abbad7f
tags: ["CRUD API testing", "bare-string deletion", "tag reset-deletion", "canonical record", "sidecar deletions", "pruebas CRUD", "commandrun"]
timestamp: 2026-10-02T05:33:21.149971+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 5
confidence: 1
---
# Summary

A CRUD probe script tested tag lifecycle operations (PUT add/modify/delete, POST reset-deletion, GET) on a user profile workspace. 26 assertions passed, but one failed: after a bare-string deletion and reset-deletion, the expected canonical record state did not match (empty list returned). The non-zero exit indicates a regression in bare-string deletion reset behavior that needs investigation.

## Facts
- Command: PYTHONPATH=/Users/davec/Desktop/DXF/imgtagplus-fork .venv/bin/python /Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c1_crud.py
- Temporary workspace: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/c1_crud_vfegj1po
- Test summary: 26 passed, 1 FAILED, overall EXIT=1
- Failing test: POST reset-deletion on bare-string record — "only the canonical record remains  -- []"
- All PUT add/modify/delete, POST reset-deletion, and GET derived-tag tests passed
- Starlette deprecation warnings were filtered from output

## Concepts
- CRUD API testing
- bare-string deletion
- tag reset-deletion
- canonical record
- sidecar deletions
- pruebas CRUD

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c1_crud.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 5 · Confidence: 1_
