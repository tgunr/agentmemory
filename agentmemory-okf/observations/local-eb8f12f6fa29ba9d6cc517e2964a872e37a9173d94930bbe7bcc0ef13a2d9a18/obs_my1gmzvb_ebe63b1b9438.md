---
type: CommandRun
title: Python crypto libraries and Chrome Safe Storage availability
description: Environment probe for pycryptodome and cryptography in system Python and the amazon-access venv
resource: agentmemory://observation/obs_my1gmzvb_ebe63b1b9438
tags: ["Python 3.13", "pycryptodome", "cryptography", "virtualenv", "Chrome Safe Storage", "macOS security command", "dependency discovery", "commandrun"]
timestamp: 2026-12-24T11:10:22.487825+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

A diagnostic terminal command checked crypto library availability and Chrome Safe Storage access. System Python has cryptography but not pycryptodome, while the amazon-access venv has neither library, although Chrome Safe Storage is accessible. The reported exit 0 is misleading because it comes from the fallback echo, so the environment check needs rerunning without the fallback for a trustworthy result.

## Facts
- System python3 is Python 3.13.2 and ~/.venvs/amazon-access/bin/python is also Python 3.13.2.
- System python3 has cryptography 50.0.2 but import Crypto fails with ModuleNotFoundError: No module named 'Crypto'.
- The ~/.venvs/amazon-access/bin/python environment has neither cryptography nor Crypto importable; both imports fail with ModuleNotFoundError.
- The command security find-generic-password -s "Chrome Safe Storage" -w succeeds with output redirected, so Chrome Safe Storage is accessible.
- The terminal command was auto-approved because script execution via a -e or -c flag triggered an always-saved approval.
- Tool metadata warns that exit_code 0 reflects the final || fallback echo, not the preceding Python checks, and the run should be treated as failed until re-run bare if a reliable status is needed.

## Concepts
- Python 3.13
- pycryptodome
- cryptography
- virtualenv
- Chrome Safe Storage
- macOS security command
- dependency discovery

_Importance: 3 · Confidence: 1_
