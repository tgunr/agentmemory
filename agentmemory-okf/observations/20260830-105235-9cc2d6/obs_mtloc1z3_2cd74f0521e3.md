---
type: CommandRun
title: hermes CLI help: send and config set
description: Explored messaging and configuration CLI capabilities
resource: agentmemory://observation/obs_mtloc1z3_2cd74f0521e3
tags: ["CLI messaging", "config management", "nested configuration keys", "commandrun"]
timestamp: 2026-09-03T15:22:40.762221+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Inspected hermes send and config set help. send provides cross-platform messaging from shell scripts reusing gateway credentials. config set accepts dotted nested keys and persists unknown keys with a warning, supporting custom keys bridged to the environment.

## Facts
- hermes send targets platforms: telegram, discord, slack, signal via bot tokens without running gateway
- Target formats: platform, platform:chat_id, platform:chat_id:thread_id, or platform:#channel-name
- hermes send supports --file, --subject, MEDIA:path for attachments, --list, --json, --quiet
- hermes send exit codes: 0 ok, 1 delivery/backend error, 2 usage error
- hermes config set supports nested keys like foo.bar.baz in ~/.hermes/config.yaml
- Unknown config keys are saved but warned; --force skips the notice
- Custom top-level keys are supported and bridged to environment for skills/external tools

## Concepts
- CLI messaging
- config management
- nested configuration keys

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
