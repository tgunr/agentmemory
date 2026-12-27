---
type: FileRead
title: Read cli.py interactive menu and argument parser
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py lines 221-311
resource: agentmemory://observation/obs_mupuk9fu_7ab826018cc4
tags: ["CLI menu", "argparse", "headless tagging", "fileread"]
timestamp: 2026-10-01T18:07:48.421991+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the interactive menu loop and argument parser in cli.py. The menu's headless tagging option (5) constructs an argparse.Namespace and delegates to imgtagplus.app.run, ensuring interactive and CLI modes stay synchronized. The parser exposes server management and tagging flags.

## Facts
- Interactive while loop prints menu and reads choice via input()
- Menu options 1-4 manage server daemon (start/stop/restart with ffsa flag)
- Menu option 5 runs headless tagging by building argparse.Namespace and calling imgtagplus.app.run(args)
- Headless tagging defaults: threshold=0.25, max_tags=20, recursive=True, model_id="clip"
- build_parser() defines --start-server, --stop-server, --restart-server, --ffsa, --sandbox, --version arguments
- Menu and argparse modes share the same run() execution path

## Concepts
- CLI menu
- argparse
- headless tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
