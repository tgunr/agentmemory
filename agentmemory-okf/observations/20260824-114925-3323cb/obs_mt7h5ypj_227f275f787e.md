---
type: Error
title: computer_use backend unavailable: packages not importable
description: post_tool_call hook, computer_use action=capture mode=ax
resource: agentmemory://observation/obs_mt7h5ypj_227f275f787e
tags: ["computer_use backend", "Python package import failure", "uv pip install", "hermes CLI", "error"]
timestamp: 2026-08-24T16:53:12.821524+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

The computer_use tool could not perform an accessibility capture because its Python backend packages were not importable despite a reportedly successful installation, likely requiring a Python restart. The error surface includes explicit uv/pip install commands for mcp, httpx2, and starlette, plus a hermes CLI fallback for the cua-driver binary.

## Facts
- Tool computer_use failed with action=capture, mode=ax
- Error: Feature 'tool.computer_use' unavailable; install reported success but packages still not importable (may require Python restart)
- Required packages: mcp==2.0.0, httpx2==2.7.0, starlette==1.3.1
- Manual fix: uv pip install 'mcp==2.0.0' 'httpx2==2.7.0' 'starlette==1.3.1' or pip install equivalent
- Fallback: run `hermes computer-use install` if cua-driver binary is missing

## Concepts
- computer_use backend
- Python package import failure
- uv pip install
- hermes CLI

_Importance: 5 · Confidence: 1_
