---
type: CommandRun
title: Python environment package check blocked by security scan
description: Attempted to locate ezdxf and cairosvg across multiple Python interpreters and caches
resource: agentmemory://observation/obs_mupuqwyj_c001467460ca
tags: ["security scan / command blocking", "Python virtual environment and site-packages discovery", "ezdxf", "cairosvg", "commandrun"]
timestamp: 2026-10-01T18:12:58.841137+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command intended to discover which Python environments have ezdxf and cairosvg installed was blocked before execution by a security scanner. The command used a loop over multiple interpreter paths and dynamic path expansion, which the scanner could not fully resolve, so it refused to run rather than risk a hidden destructive command. No package information was gathered.

## Facts
- Command iterated over candidate Python interpreters: /Users/davec/Desktop/DXF/imgtagplus/.venv/bin/python, /usr/bin/python3, /opt/homebrew/bin/python3, and ~/.venv*
- Each interpreter was to be tested for ezdxf and cairosvg module availability via importlib.util.find_spec
- Command also searched site-packages under /opt/homebrew/lib, /Library/Frameworks, /Users/davec/Library/Python, /Users/davec/Desktop/DXF for ezdxf*/cairosvg* directories
- Command also listed pip cache under ~/Library/Caches/pip and searched for ezdxf/cairosvg wheel caches
- Execution was blocked (exit_code -1, status blocked) by Tirith security scan
- Block reason: nested executable body could not be resolved; grouped/dynamically selected command body not provable; single-query mode runs without user approval
- Suggested remediation: set approvals.single_query_mode: approve in config.yaml, or use an alternative command avoiding nested/dynamic shell execution

## Concepts
- security scan / command blocking
- Python virtual environment and site-packages discovery
- ezdxf
- cairosvg

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/bin/python`
- `/usr/bin/python3`
- `/opt/homebrew/bin/python3`
- `/opt/homebrew/lib`
- `/Library/Frameworks`
- `/Users/davec/Library/Python`
- `/Users/davec/Desktop/DXF`
- `/Users/davec/Library/Caches/pip`

_Importance: 4 · Confidence: 1_
