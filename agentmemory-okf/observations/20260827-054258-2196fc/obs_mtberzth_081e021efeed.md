---
type: discovery
title: hermes_agent package location and version found
description: Searched site-packages for hermes_agent module and config interpolation patterns
resource: agentmemory://observation/obs_mtberzth_081e021efeed
tags: ["Python package discovery", "site-packages module location", "configuration interpolation", "環境変数展開", "discovery"]
timestamp: 2026-08-27T10:57:26.541241+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 4
confidence: 1
---
# Summary

Searched the Python site-packages directory for the hermes_agent module to locate its config loader. Only the dist-info metadata directory for version 0.18.2 was found; the actual package directory and any config interpolation code (load_dotenv, expandvars, ${...}) were not located, suggesting the package may not be fully installed or the module path differs.

## Facts
- Site-packages path: /opt/homebrew/Caskroom/miniconda/base/lib/python3.13/site-packages
- Found hermes_agent-0.18.2.dist-info directory but no hermes_agent package directory
- Grep for load_dotenv, ${...}, and expandvars patterns in hermes_agent returned no results
- Command exit code was 0 with no errors

## Concepts
- Python package discovery
- site-packages module location
- configuration interpolation
- 環境変数展開

## Files
- `/opt/homebrew/Caskroom/miniconda/base/lib/python3.13/site-packages/hermes_agent-0.18.2.dist-info`

_Importance: 4 · Confidence: 1_
