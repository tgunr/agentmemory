---
type: discovery
title: Viewed service-debugging skill documentation
description: skill_view for service-debugging v1.0.0 by Hermes Agent
resource: agentmemory://observation/obs_mx9cvb9v_496b0a14b870
tags: ["service debugging", "systemd unit debugging", "launchd", "local daemon debugging", "endpoint isolation", "discovery"]
timestamp: 2026-12-04T19:07:19.123471+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 3
confidence: 1
---
# Summary

The agent retrieved the service-debugging skill documentation via skill_view. The skill defines a methodology for debugging long-running local services where specific endpoints fail despite the daemon appearing healthy, focusing on systemd and launchd environments. Phase 0 covers diagnosing unit namespace/environment problems such as missing runtime directories, mount dependencies, and sandboxed root views rather than editing application code.

## Facts
- Skill name: service-debugging, version 1.0.0, author Hermes Agent, license MIT
- Platforms: linux, macos; tags: debugging, services, daemons, runtime, launchd, systemd, local-server, endpoint-isolation
- Related skill: systematic-debugging
- Covers debugging long-running local daemons (launchd/systemd) that are up but have selective endpoint failures
- Phase 0 addresses systemd unit failures (status 203/EXEC), RuntimeDirectory, RequiresMountsFor, and sandbox namespace issues with ProtectHome/ProtectSystem
- Tool call completed in 676ms with status ok, no error

## Concepts
- service debugging
- systemd unit debugging
- launchd
- local daemon debugging
- endpoint isolation

_Importance: 3 · Confidence: 1_
