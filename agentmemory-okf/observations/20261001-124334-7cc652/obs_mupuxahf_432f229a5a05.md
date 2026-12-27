---
type: CommandRun
title: Python environment probe reports missing dependencies
description: python3 /tmp/probe_env.py executed with exit_code 0
resource: agentmemory://observation/obs_mupuxahf_432f229a5a05
tags: ["Python environment probe", "missing dependencies", "ModuleNotFoundError", "ezdxf", "cairosvg", "commandrun"]
timestamp: 2026-10-01T18:17:56.304859+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

A probe script was run against the Python 3.14.7 environment to check installed packages. It reported that all checked dependencies are missing, including ezdxf, matplotlib, PIL, numpy, cairosvg, yaml, and onnxruntime. The ezdxf drawing addon and cairosvg imports both failed with ModuleNotFoundError, indicating the environment is not yet set up for CAD/SVG processing work.

## Facts
- Python executable: /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3
- Python version: 3.14.7
- site-packages: /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/lib/python3.14/site-packages
- Missing packages: ezdxf, matplotlib, PIL, numpy, cairosvg, yaml, onnxruntime
- ezdxf drawing addon FAIL: ModuleNotFoundError No module named 'ezdxf'
- cairosvg FAIL: ModuleNotFoundError No module named 'cairosvg'

## Concepts
- Python environment probe
- missing dependencies
- ModuleNotFoundError
- ezdxf
- cairosvg

## Files
- `/tmp/probe_env.py`

_Importance: 4 · Confidence: 1_
