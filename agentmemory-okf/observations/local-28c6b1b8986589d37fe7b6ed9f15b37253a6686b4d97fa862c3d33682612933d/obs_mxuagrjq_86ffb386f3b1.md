---
type: CommandRun
title: Discovery of api-server modules, docs, and tests in hermes-agent repo
description: Terminal search in ~/.hermes/hermes-agent located api_server_* files across gateway, docs, and tests
resource: agentmemory://observation/obs_mxuagrjq_86ffb386f3b1
tags: ["api-server", "API服务器", "gateway platform modules", "codebase exploration", "commandrun"]
timestamp: 2026-12-19T10:43:10.838750+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command to explore the hermes-agent repository for api-server related code. The search surfaced a broad set of api_server_* implementation modules under gateway/platforms, bilingual documentation (Chinese zh-Hans and English en), and extensive test coverage under tests/gateway. This maps the api-server feature surface across implementation, docs, and tests.

## Facts
- Command executed in ~/.hermes/hermes-agent with exit code 0 and no error (duration 1319 ms)
- website directory contains a static subdirectory
- 20+ api_server_*.py modules found under ./gateway/platforms/, including api_server.py, api_server_store.py, api_server_bot_chat.py, api_server_openai_routes.py, api_server_runs.py, and api_server_media_parts.py
- Bilingual documentation exists at ./apps/docs/content/zh-Hans/user-guide/features/api-server.md and ./apps/docs/content/en/user-guide/features/api-server.md
- 30+ test files found under ./tests/gateway/ covering runs, responses, room dispatch, auth, memory sessions, reasoning, and disconnect drain

## Concepts
- api-server
- API服务器
- gateway platform modules
- codebase exploration

## Files
- `./gateway/platforms/api_server.py`
- `./apps/docs/content/zh-Hans/user-guide/features/api-server.md`
- `./apps/docs/content/en/user-guide/features/api-server.md`
- `./tests/gateway/test_api_server_runs_import_isolation.py`

_Importance: 4 · Confidence: 1_
