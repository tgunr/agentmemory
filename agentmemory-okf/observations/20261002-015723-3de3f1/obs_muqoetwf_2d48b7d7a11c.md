---
type: file_write
title: Python env cleanup recovery manifest written
description: Manages quarantine of polluted pyenv 3.13.2 global site-packages and per-service venv isolation
resource: agentmemory://observation/obs_muqoetwf_2d48b7d7a11c
tags: ["pyenv global site-packages quarantine", "pip freeze dependency conflicts", "launchd launch agents", "per-service virtual environments", "Python environment recovery rollback", "file_write"]
timestamp: 2026-10-02T08:03:23.484693+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 8
confidence: 1
---
# Summary

A manifest documenting the quarantine of a polluted global pyenv 3.13.2 environment was written after the strategy shifted from bulk reinstall to isolated per-service venvs. The manifest preserves exact rollback commands and launch agent executable mappings so the original polluted state can be restored with a single mv if needed. It matters because it prevents reintroducing dependency conflicts while allowing clean venvs per service.

## Facts
- Wrote 4239-byte MANIFEST.md to /Users/davec/python-backup-20261002/ documenting recovery from a polluted pyenv 3.13.2 global environment (281 packages, 2.5 GB, 3 dependency conflicts).
- Strategy changed from reinstalling all 281 packages from a freeze file to quarantine plus per-service isolation, because the freeze pins matrix-client to urllib3~=1.21 against urllib3 2.7.0 and mcp-client-for-ollama to mcp~=1.12.4 against mcp 2.0.0.
- Quarantine paths: quarantine-site-packages/ (2.5 GB), quarantine-user-site-python3.13/ (16 MB, containing pyfiglet 1.0.4 and python-telegram-bot 22.8), quarantine-console-scripts/ (50 MB, 120 orphaned entry points), pyfiglet-launcher.stale (4 KB); all reversible via mv commands.
- Launch agent mapping: com.mcp.memory-server uses ~/.venvs/memory-server/bin/uvicorn (was ~/.pyenv/shims/uvicorn); com.davec.hermes.gitautocommit uses ~/.venvs/git-auto-commit/bin/python3; ai.hermes.basic-memory-obsidian-backfill PATH now leads with ~/.venvs/basic-memory-backfill/bin; all got explicit PATH with venv first, original plists backed up in plists/.
- Dependency findings: git-auto-commit imports stdlib only; basic-memory-backfill/clean_index.py imports os, sqlite3, sys only; memory_server has no requirements file and was pinned to uvicorn 0.35.0, fastapi 0.133.1, pydantic 2.13.4, SQLAlchemy 2.0.49, python-dotenv 1.2.2 based on import scan.
- Explicitly not touched: /usr/bin/python3 (3.9.6), Hermes runtime and agent venv, ai.hermes.gateway.plist, conda base and cadquery, project pins (Camera Grid/.python-version 3.13, hermes-agent 3.14); no --break-system-packages used.
- Launch agent note: launchctl list column 2 is the last exit status, not a live fault; gateway pid 75660 is running with state=running and its launcher execs the Hermes 3.14.7 toolchain directly.

## Concepts
- pyenv global site-packages quarantine
- pip freeze dependency conflicts
- launchd launch agents
- per-service virtual environments
- Python environment recovery rollback

## Files
- `/Users/davec/python-backup-20261002/MANIFEST.md`

_Importance: 8 · Confidence: 1_
