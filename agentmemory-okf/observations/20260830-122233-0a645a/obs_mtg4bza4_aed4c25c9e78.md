---
type: CommandRun
title: pip download of llama-cpp-python fails due to missing scikit-build-core
description: SSH to pve.local, venv pip, --no-build-isolation
resource: agentmemory://observation/obs_mtg4bza4_aed4c25c9e78
tags: ["pip wheel download", "scikit-build-core", "Python virtual environment build backend", "--no-build-isolation", "llama-cpp-python", "commandrun"]
timestamp: 2026-08-30T18:03:54.068601+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

Attempted to pre-download the llama-cpp-python wheel on pve.local to avoid a large network transfer later, but the build failed because scikit_build_core is not importable in the venv when using --no-build-isolation. No artifacts were produced in /tmp/lcpp_test, indicating the package cannot be built in this environment without installing the missing build backend.

## Facts
- Command executed on pve.local via SSH using ~/.hermes/hermes-agent/venv/bin/pip (Python 3.11)
- Target package: llama-cpp-python==0.2.90 with flags --no-deps --no-build-isolation -d /tmp/lcpp_test
- Failure: BackendUnavailable: Cannot import 'scikit_build_core.build' during prepare_metadata_for_build_wheel in pyproject_hooks._impl
- /tmp/lcpp_test directory was created but is empty (no wheel landed)
- Command used timeout 45 but completed before timeout with exit_code 0

## Concepts
- pip wheel download
- scikit-build-core
- Python virtual environment build backend
- --no-build-isolation
- llama-cpp-python

## Files
- `/tmp/lcpp_test`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/pip/_vendor/pyproject_hooks/_impl.py`

_Importance: 5 · Confidence: 1_
