---
type: CommandRun
title: Downloaded Tesla-T4-CPU.zip via SSH to pve.local
description: curl fetch from Hugging Face unsloth/precompiled_llama_cpp dataset, then zip listing inspection
resource: agentmemory://observation/obs_mtg50pld_a887dbc44aa2
tags: ["llama.cpp", "precompiled binaries", "Hugging Face dataset download", "SSH remote execution", "curl", "unzip archive inspection", "commandrun"]
timestamp: 2026-08-30T18:23:07.916983+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local downloaded the Tesla-T4-CPU precompiled binaries zip (~113 MB) from the unsloth Hugging Face dataset into /tmp/t4cpu.zip. The download completed successfully with HTTP 200, but inspecting the zip contents for llama-server, llama-cli, or libllama entries yielded no matches, suggesting the archive may not contain those expected binaries.

## Facts
- SSH target: pve.local; working directory /tmp
- Downloaded https://huggingface.co/datasets/unsloth/precompiled_llama_cpp/resolve/main/Tesla-T4-CPU.zip
- HTTP 200, size 118676578 bytes (~113 MB), saved to /tmp/t4cpu.zip
- curl total time 3:20.32; file owned by davec:davec, timestamp Aug 30 13:23
- unzip -l grep for "llama-server|llama-cli|libllama" returned no matching entries

## Concepts
- llama.cpp
- precompiled binaries
- Hugging Face dataset download
- SSH remote execution
- curl
- unzip archive inspection

## Files
- `/tmp/t4cpu.zip`

_Importance: 5 · Confidence: 1_
