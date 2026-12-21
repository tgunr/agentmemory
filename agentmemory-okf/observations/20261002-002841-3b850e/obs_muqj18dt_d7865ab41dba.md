---
type: file_write
title: Wrote probe_c1_crud.py test for tag CRUD over HTTP
description: FastAPI TestClient test for user/derived tag CRUD on 5 axes plus reset-deletion edge cases
resource: agentmemory://observation/obs_muqj18dt_d7865ab41dba
tags: ["FastAPI TestClient", "CRUD API testing", "tag sidecar files", "reset-deletion", "file_write"]
timestamp: 2026-10-02T05:32:50.991595+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 5
confidence: 1
---
# Summary

A test probe file was written to validate Criterion 1: full CRUD of user and derived tags over HTTP using FastAPI TestClient. The test covers add/modify/delete of user tags on all five axes, reset-deletion on canonical and bare-string deletion record shapes, and verifies 2xx responses on happy paths. LSP diagnostics flag missing imports for imgtagplus.metadata and imgtagplus.server, indicating the package may not be installed or on the Python path in this scratch environment.

## Facts
- Wrote 6066 bytes to /Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c1_crud.py
- Test creates a fake JPEG image and uses TestClient(app) against imgtagplus.server
- Tests PUT user add/modify/delete on all five axes: process, geometry_kind, material_family, machine_context, output_intent
- Tests reset-deletion on canonical record shape and bare-string deletion record
- LSP reports unresolved imports: imgtagplus.metadata and imgtagplus.server (Pyright reportMissingImports)
- Lint status ok, verified true, dirs_created true

## Concepts
- FastAPI TestClient
- CRUD API testing
- tag sidecar files
- reset-deletion

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c1_crud.py`

_Importance: 5 · Confidence: 1_
