---
type: CommandRun
title: llama_cpp import fails on pve.local due to missing libopenblas.so.0
description: SSH command to check llama_cpp version in hermes-agent venv
resource: agentmemory://observation/obs_mtg4topf_fdd5f4b9c45f
tags: ["llama_cpp", "libopenblas shared library dependency", "Python C extension loading", "venv runtime environment", "commandrun"]
timestamp: 2026-08-30T18:17:40.177125+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local attempted to import llama_cpp and print its version inside the hermes-agent virtualenv, but the import failed because the native shared library libllama.so could not load its dependency libopenblas.so.0. The pipeline exit code was 0 due to tail, masking the real failure; the command must be re-run without piping to obtain the true exit code. This is a runtime dependency issue blocking local LLM inference on the Proxmox host.

## Facts
- Command: ssh pve.local '~/.hermes/hermes-agent/venv/bin/python -c \"import llama_cpp; print(llama_cpp.__version__)\" 2&>1 | tail -20'
- RuntimeError: Failed to load shared library '/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/lib/libllama.so': libopenblas.so.0: cannot open shared object file: No such file or directory
- Missing dependency: libopenblas.so.0 is not installed on the remote host
- Reported exit_code 0 is from the tail pipeline, not the Python command; actual command failed
- Python environment: /home/davec/.hermes/hermes-agent/venv (Python 3.11)

## Concepts
- llama_cpp
- libopenblas shared library dependency
- Python C extension loading
- venv runtime environment

## Files
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/lib/libllama.so`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/_ctypes_extensions.py`

_Importance: 5 · Confidence: 1_
