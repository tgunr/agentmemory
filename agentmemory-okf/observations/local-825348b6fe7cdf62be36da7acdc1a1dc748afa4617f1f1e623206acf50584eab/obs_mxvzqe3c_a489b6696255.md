---
type: CommandRun
title: PIL _imaging ImportError in Freefall CLI serve command
description: Reading brain.log revealed a Pillow C extension import failure in Python 3.14 venv
resource: agentmemory://observation/obs_mxvzqe3c_a489b6696255
tags: ["Python", "Pillow / PIL", "ImportError", "C extension", "virtual environment", "Freefall CLI", "commandrun"]
timestamp: 2026-12-20T15:18:16.536832+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command read the Freefall brain log, which contained a traceback from running the Freefall CLI. The serve subcommand fails because server/dispatch.py imports PIL.Image, whose _imaging C extension is missing or incompatible in the Python 3.14 virtual environment. This is a runtime environment/dependency issue blocking the CLI server startup.

## Facts
- Command executed: cat ~/Library/Logs/Freefall/brain.log
- Traceback originates in freefall/cli.py cmd_serve calling server.serve
- Failure chain: server/__init__.py imports server/dispatch.py, which imports PIL.Image
- Error: ImportError: cannot import name '_imaging' from 'PIL' in Python 3.14 site-packages
- PIL path: /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/f6e7cbbd93f748d9a0ad06baf90b9951/venv/lib/python3.14/site-packages/PIL/
- Command exit_code was 0 and is_error false; the log itself contains the error

## Concepts
- Python
- Pillow / PIL
- ImportError
- C extension
- virtual environment
- Freefall CLI

## Files
- `/Users/davec/Work/freefall/src/freefall/cli.py`
- `/Users/davec/Work/freefall/src/freefall/server/__init__.py`
- `/Users/davec/Work/freefall/src/freefall/server/dispatch.py`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/f6e7cbbd93f748d9a0ad06baf90b9951/venv/lib/python3.14/site-packages/PIL/Image.py`
- `~/Library/Logs/Freefall/brain.log`

_Importance: 5 · Confidence: 1_
