---
type: file_edit
title: Update service-debugging skill with port-collision and daemon troubleshooting
description: Patch to the service-debugging skill expands Phase 2 liveness checks and adds macOS port 5000 and silent daemon debugging notes
resource: agentmemory://observation/obs_muop7lot_5ec232188767
tags: ["service debugging", "port collision", "liveness check", "AirPlay Receiver", "macOS port 5000", "daemon silent failure", "subprocess DEVNULL", "readiness probe", "file_edit"]
timestamp: 2026-09-30T22:50:13.515090+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

The skill_manage patch expanded the service-debugging skill's Phase 2 into a four-part liveness check and documented the macOS AirPlay Receiver port 5000 collision that produces false healthy responses. It also added guidance for silent DEVNULL daemon failures and incorrect interpreter/deps. This matters because it prevents misdiagnosis when a dead service appears to reply on its port.

## Facts
- Patched service-debugging skill so Phase 2 is a four-part liveness check: pid validity via os.kill on the pidfile, ps aux grep for the app/server, lsof -iTCP:$PORT -sTCP:LISTEN to find the port owner, and curl -s -i http://127.0.0.1:$PORT/health | head -5 while reading the Server header.
- A 403 with Server: AirTunes/980.77.5 indicates macOS AirPlay Receiver (ControlCenter, service commplex-main) squatting port 5000; it answers 403 to everything, so /, /health, and /api/... appear to reply, causing false positives for healthy services. Port 5000 is not free on modern macOS.
- PID liveness does not prove listener ownership; the port owner PID must be confirmed against the pidfile, and lsof names any foreign process holding the port.
- Recommended fix is to change the default source bind to a free port such as 5002 and expose overrides via a --port flag and the <APP>_PORT env var, threading one resolver through the spawn env, readiness-poll URL, and any printed URL; patching only the bind call leaves the health check polling the old port.
- A daemon started with stdout/stderr set to subprocess.DEVNULL dies silently and the CLI only reports "process started, but /health did not become ready"; reproduce in the foreground with the same env and read the traceback.
- If deps are missing, ModuleNotFoundError may mean a wrong interpreter: the daemon can be spawned with sys.executable from whatever python launched the CLI, so verify the interpreter has the app's dependencies.
- Phase 3 remains endpoint-spread isolation for locating the failing boundary.

## Concepts
- service debugging
- port collision
- liveness check
- AirPlay Receiver
- macOS port 5000
- daemon silent failure
- subprocess DEVNULL
- readiness probe
- sys.executable

_Importance: 5 · Confidence: 1_
