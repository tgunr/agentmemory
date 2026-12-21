---
type: CommandRun
title: MCP launch test: comfyui-mcp missing, git crashes, ollama_router missing
description: Diagnosing which MCP servers can run on macOS with uvx and Homebrew miniconda
resource: agentmemory://observation/obs_msrfd337_4fab6c9e1f3c
tags: ["MCP server", "uvx", "mcp-server-git", "ollama_router", "comfyui-mcp", "ModuleNotFoundError", "click CLI", "Homebrew miniconda", "commandrun"]
timestamp: 2026-08-13T11:18:26.992142+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 4
confidence: 1
---
# Summary

A diagnostic shell probe checked whether three MCP servers (comfyui-mcp, mcp-server-git via uvx, and ollama_router via miniconda python) could be launched directly. Only the uvx-installed git server resolves to a real binary, and it crashes on execution, while comfyui-mcp and ollama_router are missing entirely, so none of the three is currently usable out of the box.

## Facts
- comfyui-mcp is not installed or not on PATH; launching it fails with "timeout: failed to run command 'comfyui-mcp': No such file or directory"
- mcp-server-git resolves via uvx and its executable sits in the uv cache at /Users/davec/.cache/uv/archive-v0/4Is9_VGr9v3OGPhp/bin/mcp-server-git, but running it directly throws a traceback through click/core.py and prints no usable output
- ollama_router is not installed in the base miniconda env: /opt/homebrew/Caskroom/miniconda/base/bin/python3 -m ollama_router.server raises ModuleNotFoundError: No module named 'ollama_router'
- uv cache environment is Python 3.12 (archive-v0/4Is9_VGr9v3OGPhp/lib/python3.12)

## Concepts
- MCP server
- uvx
- mcp-server-git
- ollama_router
- comfyui-mcp
- ModuleNotFoundError
- click CLI
- Homebrew miniconda
- Python 3.12

## Files
- `/Users/davec/.cache/uv/archive-v0/4Is9_VGr9v3OGPhp/bin/mcp-server-git`

_Importance: 4 · Confidence: 1_
