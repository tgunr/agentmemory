---
type: file_write
title: Wrote probe_iso.py isolation test script
description: Scratch verification probe for crash-atomicity and spelling-loop failures
resource: agentmemory://observation/obs_muqj3zpe_8d6ec4e954cb
tags: ["crash-atomicity testing", "sidecar metadata writing", "FastAPI TestClient", "import resolution error", "probe test script", "file_write"]
timestamp: 2026-10-02T05:34:59.711547+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 5
confidence: 1
---
# Summary

A write_file operation created probe_iso.py, a diagnostic script that reproduces and isolates two previously observed failures: non-atomic sidecar writes during a simulated crash, and a spelling/normalization loop when updating user tags via the FastAPI test client. The script also surfaces import-resolution errors for the imgtagplus package in the scratch environment.

## Facts
- Wrote 1906 bytes to /Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_iso.py
- Script isolates two failures from probe_c2_c3: crash-atomicity baseline and spelling loop
- Part A tests write_tag_sidecar crash safety: monkeypatches json.dump to raise mid-write, asserts file unchanged, no .imgtagplus-*.tmp litter, and JSON remains valid
- Part B exercises PUT /api/tags/user with variant axis spellings (PROCESS, Process, geometry-kind, geometry kind, MachineContext) and prints status codes and axes
- LSP diagnostics report unresolved imports for imgtagplus.metadata and imgtagplus.server (Pyright reportMissingImports)
- Lint status ok; dirs_created true; verified true

## Concepts
- crash-atomicity testing
- sidecar metadata writing
- FastAPI TestClient
- import resolution error
- probe test script

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_iso.py`

_Importance: 5 · Confidence: 1_
