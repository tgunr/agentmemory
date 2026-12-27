---
type: discovery
title: Viewed service-debugging skill documentation
description: skill_view returned content for debugging local daemons
resource: agentmemory://observation/obs_muuqvfmp_32a27a6dd144
tags: ["service debugging", "daemon debugging", "launchd", "systemd", "endpoint isolation", "runtime ABI mismatch", "port collision", "discovery"]
timestamp: 2026-10-05T04:23:22.076643+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

The agent viewed the service-debugging skill, which documents how to debug long-running local daemons that are up but misbehaving. It emphasizes that the daemon's runtime binary can differ from the shell's, so rebuilds must target the worker's node/python, and it prescribes a four-part liveness check to avoid false positives from stale pid files or foreign port listeners. Notably, macOS port 5000 is squatted by AirPlay Receiver, so services defaulting to 5000 appear healthy but return 403s.

## Facts
- Skill name: service-debugging, version 1.0.0, author Hermes Agent, license MIT
- Platforms: linux, macos; tags include debugging, services, daemons, launchd, systemd, endpoint-isolation
- Related skill: systematic-debugging
- Phase 1: verify running process's actual runtime binary, which may differ from the interactive shell's node/python
- Phase 2: four-part liveness check — pid validity, process identity, port ownership via lsof, Server header via curl
- macOS port 5000 is occupied by AirPlay Receiver (commplex-main), causing false-positive health responses
- Recommend fixing default port to a free port like 5002 and exposing --port flag plus env override

## Concepts
- service debugging
- daemon debugging
- launchd
- systemd
- endpoint isolation
- runtime ABI mismatch
- port collision

_Importance: 4 · Confidence: 1_
