---
type: file_write
title: Wrote Python diagnostic probe for yaml import path issue
description: Script to debug why import yaml fails despite existing in venv site-packages
resource: agentmemory://observation/obs_muurqtr2_9c46588dca45
tags: ["Python import system", "sys.path", "venv site-packages", "importlib.util.find_spec", "Python path debugging", "file_write"]
timestamp: 2026-10-05T04:47:46.714243+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A Python diagnostic script was written to /private/tmp/hermes-path-probe.py to investigate why `import yaml` fails with "No module named 'yaml'" even though yaml exists in a venv's site-packages. The hypothesis is that the venv site-packages directory is not on sys.path. The probe gathers interpreter metadata, sys.path contents, site configuration, filesystem accessibility, finder behavior, and import results across three different Python interpreters without PYTHONPATH set.

## Facts
- Wrote 5047 bytes to /private/tmp/hermes-path-probe.py
- Script targets three interpreters: venv313 (/Users/davec/.venv/bin/python3), pyenv313base (/Users/davec/.pyenv/versions/3.13.2/bin/python3.13), agentvenv311 (/Users/davec/.hermes/hermes-agent/venv/bin/python3)
- Probe collects sys.version, sys.executable, sys.prefix, base_prefix, interpreter flags (no_site, no_user_site, ignore_environment, isolated, safe_path), cwd, argv
- Checks full sys.path, whether VENV_SP (/Users/davec/.venv/lib/python3.13/site-packages) is in sys.path, site.getsitepackages(), user site packages
- Performs os.path.isdir/isfile/os.access checks on the yaml directory and lists its contents
- Uses importlib.util.find_spec("yaml") and attempts import yaml, recording results per interpreter
- Dumps sys.meta_path finder types and path_importer_cache keys
- Runs subprocess with BASE_ENV (no PYTHONPATH) to observe native site resolution

## Concepts
- Python import system
- sys.path
- venv site-packages
- importlib.util.find_spec
- Python path debugging

## Files
- `/private/tmp/hermes-path-probe.py`

_Importance: 5 · Confidence: 1_
