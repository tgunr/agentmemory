---
type: CommandRun
title: Identified PID 66067 as hermes_cli gateway process
description: ps lookup of PID 66067 and port 46780 owner
resource: agentmemory://observation/obs_mwzg3nws_702e781552aa
tags: ["process inspection", "ps command", "Hermes CLI gateway", "Python module execution", "port ownership troubleshooting", "commandrun"]
timestamp: 2026-11-27T20:40:05.836574+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 3
confidence: 1
---
# Summary

Queried the local process table to determine which process was listening on pve.local:46780. The owner is the Hermes CLI gateway running with the default profile under the bundled Python 3.14.9 interpreter, parented by PID 66064. This confirms the mystery port/connection belongs to the user's own Hermes gateway rather than an unknown service.

## Facts
- PID 66067 has PPID 66064
- Command line: /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3 -m hermes_cli.main --profile default gateway run --quiet
- Process owned by user davec, started 7:40AM, accumulated ~10:21.98 CPU time
- Memory usage ~0.3% (RSS ~99856 KB), thread count 0.9% CPU
- Exit code 0; the grep on 66067 returned the same single process (no duplicate matches)

## Concepts
- process inspection
- ps command
- Hermes CLI gateway
- Python module execution
- port ownership troubleshooting

## Files
- `/Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3`

_Importance: 3 · Confidence: 1_
