---
type: CommandRun
title: Environment check for Amazon readonly venv
description: Terminal inspection of venv, packages, secret-tool, and hermes config
resource: agentmemory://observation/obs_mxugj5x0_4aea45f5e556
tags: ["Python virtual environment", "pip package listing", "environment probing", "commandrun"]
timestamp: 2026-12-19T13:33:00.468597+00:00
source: agentmemory
session_id: local-8fe367c83d5985223f84db34d4940fad8f68d7aa3242bbed390b3166f4bef526
importance: 4
confidence: 1
---
# Summary

A reconnaissance command inspected the amz-readonly virtual environment to determine available tooling and credentials setup. The venv exists with standard activation scripts and Python 3.14, but no Amazon or Playwright packages are installed, secret-tool is missing, and the ~/.hermes/amazon-access credential directory is absent, indicating the environment is not yet configured for Amazon access.

## Facts
- Command ran in ~/.venvs/amz-readonly/bin with exit code 0 and duration 646ms
- Virtualenv activation scripts present: activate, activate.bat, activate.csh, activate.fish, activate.nu, activate.ps1, activate_this.py, deactivate.bat
- Python tooling available: pygmentize, py.test, pytest, python, python3, python3.14
- pip list filtered for amazon|playwright returned no matching packages
- secret-tool is not installed (command not found)
- Directory ~/.hermes/amazon-access does not exist

## Concepts
- Python virtual environment
- pip package listing
- environment probing

## Files
- `~/.venvs/amz-readonly/bin`
- `~/.hermes/amazon-access`

_Importance: 4 · Confidence: 1_
