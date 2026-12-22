---
type: discovery
title: Investigated hermes_agent 0.18.2 editable install layout
description: Checked RECORD and site-packages for gateway/__init__.py and package dirs
resource: agentmemory://observation/obs_mtbesnn1_3d77b9d84a5f
tags: ["Python editable install", "site-packages RECORD", "dist-info", "hermes_agent", "discovery"]
timestamp: 2026-08-27T10:57:57.390353+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to locate gateway/__init__.py within the hermes_agent package and inspect the top-level site-packages directories. The RECORD has no gateway/__init__.py entry, and the directory listing reveals only the dist-info for hermes_agent, consistent with an editable install where the actual package source lives elsewhere.

## Facts
- Package hermes_agent version 0.18.2 is installed in /opt/homebrew/Caskroom/miniconda/base/lib/python3.13/site-packages/
- RECORD contains no entry for gateway/__init__.py (grep returned nothing)
- First RECORD entries are console scripts: hermes, hermes-acp, hermes-agent, plus editable install files __editable__.hermes_agent-0.18.2.pth and __editable___hermes_agent_0_18_2_finder.py
- site-packages listing shows hermes_agent-0.18.2.dist-info but no hermes_agent/ package directory matched the grep pattern
- Install is an editable (PEP 660-style) install, indicated by the .pth and finder files

## Concepts
- Python editable install
- site-packages RECORD
- dist-info
- hermes_agent

## Files
- `/opt/homebrew/Caskroom/miniconda/base/lib/python3.13/site-packages/hermes_agent-0.18.2.dist-info/RECORD`
- `/opt/homebrew/Caskroom/miniconda/base/lib/python3.13/site-packages/__editable__.hermes_agent-0.18.2.pth`

_Importance: 5 · Confidence: 1_
