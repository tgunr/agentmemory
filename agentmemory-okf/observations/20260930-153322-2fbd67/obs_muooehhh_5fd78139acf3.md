---
type: discovery
title: No dotenv usage; port 5000 documented across docs
description: Configuration relies solely on environment variables, no .env file loading
resource: agentmemory://observation/obs_muooehhh_5fd78139acf3
tags: ["environment variables", "configuration", "port 5000", "discovery"]
timestamp: 2026-09-30T22:27:35.040262+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

The project does not use dotenv or .env files; all configuration is read directly from os.environ (IMGTAGPLUS_PORT, IMGTAGPLUS_HOST, IMGTAGPLUS_LOOPBACK, IMGTAGPLUS_FFSA, IMGTAGPLUS_SANDBOX_DIR, etc.). Port 5000 is the documented default and is referenced consistently across API, operations, README, and SPEC documentation.

## Facts
- No python-dotenv or load_dotenv found in any *.py file or pyproject.toml
- No .env* files exist in the project root
- Port 5000 is referenced in docs/OPERATIONS.md, docs/API.md, README.md, and SPEC.md
- cli.py:93 reads IMGTAGPLUS_PORT with default "5000"
- server.py:589-591 resolves host from IMGTAGPLUS_HOST or IMGTAGPLUS_LOOPBACK

## Concepts
- environment variables
- configuration
- port 5000

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus/docs/OPERATIONS.md`
- `/Users/davec/Desktop/DXF/imgtagplus/docs/API.md`
- `/Users/davec/Desktop/DXF/imgtagplus/README.md`
- `/Users/davec/Desktop/DXF/imgtagplus/SPEC.md`

_Importance: 3 · Confidence: 1_
