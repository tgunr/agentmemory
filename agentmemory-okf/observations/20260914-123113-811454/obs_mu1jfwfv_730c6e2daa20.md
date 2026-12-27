---
type: FileRead
title: Read service-debugging skill documentation
description: Read /Users/davec/.hermes/skills/software-development/service-debugging/SKILL.md (lines 1-40 of 89)
resource: agentmemory://observation/obs_mu1jfwfv_730c6e2daa20
tags: ["service debugging", "local daemons", "launchd/systemd", "native modules / ABI", "fileread"]
timestamp: 2026-09-14T17:50:00.937710+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 2
confidence: 1
---
# Summary

Read the service-debugging skill file which documents how to debug local daemons under launchd/systemd that are running but misbehaving on specific endpoints. The read was truncated at line 40 of 89, showing YAML frontmatter and Phase 1 about runtime mismatch between worker process and shell. The file covers native module ABI errors and verifying the actual running process's runtime binary.

## Facts
- File path: /Users/davec/.hermes/skills/software-development/service-debugging/SKILL.md
- Skill: service-debugging, version 1.0.0, author Hermes Agent, license MIT
- Platforms: linux, macos; tags: debugging, services, daemons, runtime, launchd, systemd, local-server, endpoint-isolation
- Related skill: systematic-debugging
- File is 89 lines, 5076 bytes, truncated at line 40; offset=41 needed to continue
- Content covers debugging long-running local services that respond on port but specific endpoints fail
- Phase 1 instructs verifying daemon's actual runtime (node/python binary) vs interactive shell runtime using pgrep, lsof, launchctl
- Native module ABI mismatch (process.versions.modules / NODE_MODULE_VERSION) can persist after rebuild if wrong runtime used

## Concepts
- service debugging
- local daemons
- launchd/systemd
- native modules / ABI

## Files
- `/Users/davec/.hermes/skills/software-development/service-debugging/SKILL.md`

_Importance: 2 · Confidence: 1_
