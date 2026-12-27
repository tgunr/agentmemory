---
type: CommandRun
title: Inspect llama_cpp server body parameter extraction
description: SSH to pve.local, read app.py lines 480-520
resource: agentmemory://observation/obs_mtg5u8zq_45e3c8cf2e47
tags: ["llama_cpp server", "Pydantic model_dump", "Python source inspection", "commandrun"]
timestamp: 2026-08-30T18:46:06.082952+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

The agent ran a remote awk command to read a targeted slice of the llama_cpp Python server source, revealing how request body fields are extracted: body_model is taken from body.model, an exclude set is built, and kwargs are produced via body.model_dump(exclude=exclude). This shows how the server prepares keyword arguments from a Pydantic request body before downstream handling.

## Facts
- Executed ssh command on pve.local to inspect ~/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/app.py
- awk filtered lines 480-520 for indented assignments and stopped after 3 matches
- Line 486: body_model = body.model
- Line 487: exclude = {
- Line 493: kwargs = body.model_dump(exclude=exclude)

## Concepts
- llama_cpp server
- Pydantic model_dump
- Python source inspection

## Files
- `~/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/app.py`

_Importance: 3 · Confidence: 1_
