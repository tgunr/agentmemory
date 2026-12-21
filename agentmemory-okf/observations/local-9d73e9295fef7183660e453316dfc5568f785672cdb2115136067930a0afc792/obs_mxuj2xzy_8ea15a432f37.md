---
type: CommandRun
title: Installed amazon-access with browser and test extras into venv
description: Editable install succeeded and CLI entrypoints verified
resource: agentmemory://observation/obs_mxuj2xzy_8ea15a432f37
tags: ["uv pip install", "editable install", "Python virtual environment", "Playwright browser automation", "pytest testing", "CLI entrypoints", "attribute dependency install", "Amazon order access skill", "commandrun"]
timestamp: 2026-12-19T14:44:22.558764+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

Installed the amazon-access skill package in editable mode into the ~/.venvs/amazon-access virtual environment with both the browser (playwright) and test (pytest) extras. The install completed cleanly and confirmed both CLI entrypoints (amazon-access and amazon-orders) are available, enabling subsequent browser automation and test runs.

## Facts
- Command run in /home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access: uv pip install --python ~/.venvs/amazon-access/bin/python -e '.[browser,test]'
- Exit code 0; duration 3481ms; timeout 420s
- Resolved 8 packages; built and installed amazon-access==0.2.0 in editable mode from file:///home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access
- Also installed greenlet==3.5.6, iniconfig==2.3.1, packaging==26.4, playwright==1.66.1, pluggy==1.7.0, pygments==2.21.0, pytest==9.2.0
- Downloaded playwright wheel of 52.2MiB during install
- Entrypoints present in ~/.venvs/amazon-access/bin: amazon-access, amazon-orders

## Concepts
- uv pip install
- editable install
- Python virtual environment
- Playwright browser automation
- pytest testing
- CLI entrypoints
- attribute dependency install
- Amazon order access skill

## Files
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access`
- `~/.venvs/amazon-access/bin`
- `~/.venvs/amazon-access/bin/python`

_Importance: 4 · Confidence: 1_
