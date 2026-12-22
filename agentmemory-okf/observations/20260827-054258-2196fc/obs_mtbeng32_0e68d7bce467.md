---
type: discovery
title: hermes package not importable; dotenv search aborted
description: Terminal command run to locate hermes package and grep for env interpolation/dotenv usage
resource: agentmemory://observation/obs_mtbeng32_0e68d7bce467
tags: ["dotenv", "environment variable interpolation", "Python package discovery", "discovery"]
timestamp: 2026-08-27T10:53:54.346564+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 2
confidence: 1
---
# Summary

A terminal command tried to locate the hermes Python package and inspect its source for dotenv loading or environment variable interpolation, but hermes was not importable in the current Python environment, so PKG was empty and no files were searched. This means the project's env interpolation behavior could not be inspected at this time.

## Facts
- Command attempted to resolve hermes package path via python3 -c import hermes; PKG came out empty
- Output confirmed "(hermes package not importable from this python)"
- Search patterns included load_dotenv, dotenv, expandvars, ${, and interpolat across *.py files
- No source files were searched because PKG was empty; grep never executed against hermes
- Command exit code was 0 with no error

## Concepts
- dotenv
- environment variable interpolation
- Python package discovery

_Importance: 2 · Confidence: 1_
