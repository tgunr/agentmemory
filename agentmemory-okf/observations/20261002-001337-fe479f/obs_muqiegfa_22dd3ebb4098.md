---
type: CommandRun
title: Inspected server.py log endpoint, uvicorn startup, and __main__.py entry point
description: Workdir: /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqiegfa_22dd3ebb4098
tags: ["FastAPI", "uvicorn", "Python module entry point (__main__.py)", "CLI log file download", "commandrun"]
timestamp: 2026-10-02T05:15:08.322921+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

A terminal command inspected lines 758-776 of imgtagplus/server.py, printed imgtagplus/__main__.py, and grepped for uvicorn/def main. The output shows the app exposes a log download API endpoint, starts uvicorn on localhost:5000 when run directly, and the module entry point routes to cli.main().

## Facts
- imgtagplus/server.py defines a FastAPI GET /api/logs/download endpoint that returns the newest log file from DEFAULT_LOG_DIR matching imgtagplus_*.log, sorted by mtime
- start_server(host="127.0.0.1", port=5000) runs the FastAPI app via uvicorn.run(app, host, port, log_level="warning")
- server.py has if __name__ == "__main__": start_server() and imports uvicorn at line 22
- imgtagplus/__main__.py is the entry point for python -m imgtagplus and delegates to from imgtagplus.cli import main; main()

## Concepts
- FastAPI
- uvicorn
- Python module entry point (__main__.py)
- CLI log file download

## Files
- `imgtagplus/server.py`
- `imgtagplus/__main__.py`

_Importance: 4 · Confidence: 1_
