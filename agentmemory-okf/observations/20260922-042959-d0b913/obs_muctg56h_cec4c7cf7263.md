---
type: FileRead
title: View service-debugging skill content
description: Retrieved skill definition for debugging local daemons with selective endpoint failures
resource: agentmemory://observation/obs_muctg56h_cec4c7cf7263
tags: ["service debugging", "daemon runtime mismatch", "endpoint isolation", "native module ABI", "launchd", "systemd", "fileread"]
timestamp: 2026-09-22T15:15:36.375886+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

The skill_view tool successfully retrieved the service-debugging skill, which covers debugging long-running local services that are up but misbehaving. It emphasizes verifying the daemon's actual runtime (not the shell's), isolating failing boundaries via endpoint spread testing, and checking registration logs. Phase 3 content was truncated.

## Facts
- Skill name: service-debugging, version 1.0.0, author Hermes Agent, license MIT
- Platforms: linux, macos; tags: debugging, services, daemons, runtime, launchd, systemd, local-server, endpoint-isolation
- Related skill: systematic-debugging (covers code root cause; this covers runtime/service misbehavior)
- Phase 1: Verify the running process's actual runtime differs from shell; rebuild native modules against worker's binary
- Phase 2: Isolate failing boundary via endpoint spread; siblings 200 with one 500 means function-specific failure
- Test with minimal payload; check startup/registration log for [REGISTERED]/[UNREGISTERED] entries
- Phase 3 content was truncated in output

## Concepts
- service debugging
- daemon runtime mismatch
- endpoint isolation
- native module ABI
- launchd
- systemd

_Importance: 5 · Confidence: 1_
