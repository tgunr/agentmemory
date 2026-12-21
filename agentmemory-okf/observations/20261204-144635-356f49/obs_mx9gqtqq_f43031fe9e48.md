---
type: CommandRun
title: Python 3.11 and shapely package discovery via glob
description: Terminal command checked for Python 3.11 binaries and shapely installation files
resource: agentmemory://observation/obs_mx9gqtqq_f43031fe9e48
tags: ["Python package discovery", "shapely library", "glob pattern matching", "Python 3.11 environment", "commandrun"]
timestamp: 2026-12-04T20:55:48.242540+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 3
confidence: 1
---
# Summary

A diagnostic Python command was executed to locate Python 3.11 installations and verify shapely package availability. The search confirmed shapely 2.1.0 is installed under Homebrew's Python 3.11 site-packages with its native extensions present, while no standalone Python 3.11 binaries were found at the expected locations. This matters for confirming the Python environment has the geospatial dependencies needed for the project.

## Facts
- Command ran python3 -c to glob multiple paths for Python 3.11 installations and shapely/geos/ezdxf packages
- No Python 3.11 binaries found at Homebrew, pyenv, hermes, or /usr/local paths
- shapely 2.1.0 found at /opt/homebrew/lib/python3.11/site-packages/shapely with dist-info present
- No geos or ezdxf packages found in site-packages
- Shapely directory contains 41 files including _geos.cpython-311-darwin.so and lib.cpython-311-darwin.so
- Exit code 0, command auto-approved via saved 'always' approval

## Concepts
- Python package discovery
- shapely library
- glob pattern matching
- Python 3.11 environment

## Files
- `/opt/homebrew/lib/python3.11/site-packages/shapely`

_Importance: 3 · Confidence: 1_
