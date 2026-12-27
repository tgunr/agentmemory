---
type: CommandRun
title: CLI server flags found; module import fails under uv run
description: imgtagplus/cli.py defines --start-server/--stop-server/--restart-server
resource: agentmemory://observation/obs_muwpolod_2d63cab90610
tags: ["Python packaging", "CLI argument parsing", "uv run module resolution", "commandrun"]
timestamp: 2026-10-06T13:25:36.057726+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

The CLI defines server lifecycle flags in cli.py around lines 241-243, but invoking the entrypoint via `uv run imgtagplus` fails because the imgtagplus package is not installed/importable in that environment. The grep confirms no "ffsa" or "full.file" references exist in cli.py.

## Facts
- Running `uv run imgtagplus --start-server --help` fails with ModuleNotFoundError: No module named 'imgtagplus'
- imgtagplus/cli.py lines 241-243 define --start-server, --stop-server, --restart-server arguments
- grep for "ffsa" and "full.file" patterns returned no matches

## Concepts
- Python packaging
- CLI argument parsing
- uv run module resolution

## Files
- `imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
