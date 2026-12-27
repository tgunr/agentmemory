---
type: CommandRun
title: llama-cpp-python install succeeds but import fails loading shared library
description: SSH to pve.local, hermes-agent venv python3.11, wheel installed but ctypes.CDLL load fails
resource: agentmemory://observation/obs_mtg4tisb_e817cb5ca1f8
tags: ["pip wheel install", "llama_cpp Python bindings", "ctypes shared library loading", "Python virtual environment", "remote SSH execution", "commandrun"]
timestamp: 2026-08-30T18:17:32.502137+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 6
confidence: 1
---
# Summary

The llama-cpp-python wheel installed successfully on pve.local via SSH into the hermes-agent virtual environment, but importing llama_cpp failed at runtime when _ctypes_extensions.py tried to load the native shared library via ctypes.CDLL. No llama entrypoints appeared in the venv bin directory. The exit code 0 is an artifact of piping through head/tail and does not reflect the actual Python import failure.

## Facts
- Installed wheel: /tmp/llama_cpp_python-0.3.9+openblas_avx_f16c-cp311-cp311-manylinux_2_31_x86_64.whl
- pip reported: Successfully installed llama-cpp-python-0.3.9
- Target host: pve.local via SSH
- Venv: /home/davec/.hermes/hermes-agent/venv, Python 3.11
- No llama entrypoints found in ~/.hermes/hermes-agent/venv/bin/
- Import failed in _ctypes_extensions.py line 67 at ctypes.CDLL(str(lib_path), ...)
- Reported exit_code 0 is misleading—it belongs to the final pipe command (head), not the Python import
- Observation hint: treat run as FAILED; re-run without pipe to get real exit code

## Concepts
- pip wheel install
- llama_cpp Python bindings
- ctypes shared library loading
- Python virtual environment
- remote SSH execution

## Files
- `/tmp/llama_cpp_python-0.3.9+openblas_avx_f16c-cp311-cp311-manylinux_2_31_x86_64.whl`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/_ctypes_extensions.py`

_Importance: 6 · Confidence: 1_
