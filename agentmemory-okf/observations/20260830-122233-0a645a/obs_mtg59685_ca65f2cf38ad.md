---
type: CommandRun
title: llama.cpp server startup failed on pve.local
description: Remote SSH process exited with code 1 because pydantic_settings is missing
resource: agentmemory://observation/obs_mtg59685_ca65f2cf38ad
tags: ["llama-cpp-python server", "pydantic_settings", "SSH remote command execution", "Python virtual environment dependency", "commandrun"]
timestamp: 2026-08-30T18:29:42.722259+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

The remote llama.cpp server process started the shell and printed a user startup message, then failed during Python imports. The immediate failure is ModuleNotFoundError for pydantic_settings in the activated Hermes venv, so the server never opened port 8080.

## Facts
- Command: ssh pve.local 'cd ~ && source ~/.hermes/hermes-agent/venv/bin/activate && exec python -m llama_cpp.server --model ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf --n_gpu_layers 0 --n_ctx 8192 --n_threads 48 --host 127.0.0.1 --port 8080'
- Process session proc_59641cdf84e8 exited with exit_code 1 and termination_source empty.
- The Python 3.11 venv at ~/.hermes/hermes-agent/venv lacks the pydantic_settings module; the import chain is llama_cpp.server.__main__ -> app -> model -> settings -> pydantic_settings.BaseSettings.

## Concepts
- llama-cpp-python server
- pydantic_settings
- SSH remote command execution
- Python virtual environment dependency

## Files
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/settings.py`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/__main__.py`

_Importance: 4 · Confidence: 1_
