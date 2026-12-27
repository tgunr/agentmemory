---
type: file_write
title: Wrote patch script for llama.cpp middleware fix
description: /tmp/pve-llm/patch_mw_fix.py
resource: agentmemory://observation/obs_mtg61asn_d3bad2dad431
tags: ["FastAPI Middleware wrapper", "middleware registration", "llama.cpp server patching", "file_write"]
timestamp: 2026-08-30T18:51:35.012119+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A patch script was written to disk that corrects middleware registration in the llama.cpp FastAPI server app.py by wrapping _JsonSchemaRewriteMiddleware in FastAPI's Middleware class and prepending it to the existing middleware list, then clearing the bytecode cache.

## Facts
- Wrote 1180-byte Python patch script to /tmp/pve-llm/patch_mw_fix.py (resolved: /private/tmp/pve-llm/patch_mw_fix.py)
- Script targets /home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/app.py
- Fix replaces bare middleware= with Middleware wrapper: middleware=[Middleware(_JsonSchemaRewriteMiddleware)] + list(middleware)
- Script also deletes stale __pycache__/app.cpython-311.pyc and verifies the default line exists before patching
- Write verified, lint status ok, dirs_created=true

## Concepts
- FastAPI Middleware wrapper
- middleware registration
- llama.cpp server patching

## Files
- `/private/tmp/pve-llm/patch_mw_fix.py`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/app.py`

_Importance: 5 · Confidence: 1_
