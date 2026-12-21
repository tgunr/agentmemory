---
type: CommandRun
title: Created new hermes profile "worker" and verified configuration
description: Profile creation via hermes CLI with auto-synced skills and shell wrapper
resource: agentmemory://observation/obs_muqnjybx_07952f548343
tags: ["hermes profile management", "CLI profile creation", "bundled skills sync", "shell wrapper alias", "multiplexed gateway", "API key configuration", "SOUL.md personality customization", "配置文件", "commandrun"]
timestamp: 2026-10-02T07:39:22.890194+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

The agent created a new hermes profile named "worker" from the ~/.hermes directory, which generated the profile folder, synced 58 bundled skills, and installed a CLI wrapper at /Users/davec/.local/bin/worker. Verification confirmed the profile exists with the kilo-auto/efficient (kilocode) model, a running gateway, and existing .env and SOUL.md files. The profile still lacks its own API keys and will fall back to shell environment keys until `worker setup` is run.

## Facts
- Command run from ~/.hermes: hermes profile create worker, then hermes profile show worker to verify
- Exit code 0; profile 'worker' created at /Users/davec/.hermes/profiles/worker
- 58 bundled skills synced into the new profile
- Wrapper/alias created: /Users/davec/.local/bin/worker, mapping to `hermes -p worker`
- Profile model is kilo-auto/efficient (kilocode); gateway status: running
- .env and SOUL.md exist in the profile directory; SOUL.md customizes personality
- Warning: the profile has no API keys yet — run 'worker setup' first, otherwise it inherits keys from the shell environment
- Profile is served by the running multiplexed gateway; adding a bot token makes it connect
- Suggested next steps: worker setup (API keys/model), worker chat

## Concepts
- hermes profile management
- CLI profile creation
- bundled skills sync
- shell wrapper alias
- multiplexed gateway
- API key configuration
- SOUL.md personality customization
- 配置文件
- 命令行工具

## Files
- `/Users/davec/.hermes/profiles/worker`
- `/Users/davec/.hermes/profiles/worker/SOUL.md`
- `/Users/davec/.hermes/profiles/worker/.env`
- `/Users/davec/.local/bin/worker`

_Importance: 5 · Confidence: 1_
