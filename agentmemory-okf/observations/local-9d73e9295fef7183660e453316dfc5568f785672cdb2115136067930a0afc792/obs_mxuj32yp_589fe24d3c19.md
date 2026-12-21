---
type: CommandRun
title: amazon-access init fails: secret-tool not installed
description: Config file staged with 600 perms, but CLI aborts on missing libsecret backend
resource: agentmemory://observation/obs_mxuj32yp_589fe24d3c19
tags: ["CLI initialization / CLI 初始化", "secret-tool (libsecret)", "secrets backend unavailable", "credential storage", "Python venv", "config file permissions chmod 600", "subprocess FileNotFoundError", "commandrun"]
timestamp: 2026-12-19T14:44:28.993973+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

Staging of the amazon-access config succeeded (directory created, example config copied, mode 600 applied), but the init step failed because the secrets backend requires the libsecret CLI `secret-tool`, which is not installed. Initialization cannot proceed until secret-tool is installed or an alternative backend is configured.

## Facts
- Command created ~/.hermes/amazon-access, copied /home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/config.example.toml to ~/.hermes/amazon-access/config.toml (cp -n, so existing file not overwritten), and chmod 600 on it.
- Ran ~/.venvs/amazon-access/bin/amazon-access init; inner exit code was 1, though the wrapper shell returned 0 because the trailing echo succeeded.
- Failure chain: cli.py _ensure_keys -> store.get() -> secrets.py SecretStore.get() -> secret-tool backend lookup -> default_runner subprocess.run raised FileNotFoundError: 'secret-tool'.
- Final exception: amazon_access.secrets.BackendUnavailable: secret-tool is not installed.
- secret-tool is the libsecret CLI the backend shells out to; it is not present on this system (Python is /home/davec/miniconda/lib/python3.13).
- Backend invocation uses self.secret_tool_bin with subprocess timeout=30 and capture_output=True.

## Concepts
- CLI initialization / CLI 初始化
- secret-tool (libsecret)
- secrets backend unavailable
- credential storage
- Python venv
- config file permissions chmod 600
- subprocess FileNotFoundError

## Files
- `~/.hermes/amazon-access/config.toml`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/config.example.toml`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/secrets.py`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/cli.py`
- `/home/davec/.venvs/amazon-access/bin/amazon-access`

_Importance: 5 · Confidence: 1_
