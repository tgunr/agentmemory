---
type: CommandRun
title: Queried Hugging Face API for llama-cpp-python wheels via SSH
description: ssh pve.local curl dataset API listing llama_cpp_python wheel siblings
resource: agentmemory://observation/obs_mtg4svj4_27b4d850fbae
tags: ["Hugging Face API", "llama-cpp-python", "prebuilt wheels", "SSH remote execution", "Python package distribution", "commandrun"]
timestamp: 2026-08-30T18:17:02.363828+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

The agent ran a remote command over SSH to pve.local that queried the Hugging Face datasets API for AIencoder/llama-cpp-wheels and parsed the JSON response to print available wheel filenames. The listing confirms the dataset hosts prebuilt llama-cpp-python binaries for version 0.1.30 across many Python versions and platforms, which helps identify the correct wheel for a target environment. The command completed successfully with no errors.

## Facts
- Executed ssh pve.local 'curl -sL --max-time 20 "https://huggingface.co/api/datasets/AIencoder/llama-cpp-wheels" | python3 -c ...' to list dataset siblings
- Dataset: AIencoder/llama-cpp-wheels on Hugging Face
- Output shows llama_cpp_python 0.1.30 wheels for CPython 3.7, 3.8, 3.9, 3.10, 3.11 and PyPy 3.7, 3.8, 3.9
- Platforms include macosx_10_9_x86_64, win32, win_amd64, manylinux_2_17_i686/x86_64
- Wheel file sizes returned as None by the API
- Output was piped through head -30; version 0.1.31 wheels just starting to appear at the end
- Command exited with code 0 and no error

## Concepts
- Hugging Face API
- llama-cpp-python
- prebuilt wheels
- SSH remote execution
- Python package distribution

_Importance: 3 · Confidence: 1_
