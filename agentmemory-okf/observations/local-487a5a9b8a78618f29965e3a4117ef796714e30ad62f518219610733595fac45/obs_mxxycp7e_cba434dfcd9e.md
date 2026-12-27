---
type: CommandRun
title: Listed Hermes agent, fresh, and backup directories
description: Read-only ls -la of three Hermes-related directories under /Users/davec; output truncated by head -60
resource: agentmemory://observation/obs_mxxycp7e_cba434dfcd9e
tags: ["Hermes agent framework", "directory layout inspection", "config backup", "git repository", "terminal ls command", "commandrun"]
timestamp: 2026-12-22T00:15:10.490720+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

The agent inspected three Hermes-related directories on macOS to compare layouts of the active install (.hermes-agent-local as a source checkout), the fresh runtime (.hermes-fresh with config, credentials, git history, and gateway process files), and the backups directory. This reveals the environment's directory structure for later configuration or troubleshooting. The backups listing was cut off by the head -60 pipe limit.

## Facts
- Command ran `ls -la ~/.hermes-fresh ~/.hermes_backups ~/.hermes-agent-local 2>/dev/null | head -60` and completed successfully (no error), 111ms duration.
- /Users/davec/.hermes-agent-local is a full Hermes agent source checkout containing AGENTS.md (69,824 bytes), CONTRIBUTING.md (45,710 bytes), Dockerfile, cli.py (64,043 bytes), batch_runner.py (57,245 bytes), hermes_bootstrap.py, agent/, hermes_cli/, gateway/, cron/, docker/, and config examples; files dated Jul 6 08:02.
- /Users/davec/.hermes-fresh is a runtime config directory with a .git repo, config.yaml (5,045 bytes), config.yaml.bak.20260705_134123 backup (72,170 bytes), SOUL.md, .env (23,389 bytes, permissions -rw-------), auth.json (10,023 bytes, permissions -rw-------), gateway.pid/gateway_state.json (suggests a running gateway), plus subdirectories hermes-agent, bin, cron, hooks, cache, and more.
- /Users/davec/.hermes_backups was included in the command but its contents were not visible in output due to the head -60 truncation.

## Concepts
- Hermes agent framework
- directory layout inspection
- config backup
- git repository
- terminal ls command

## Files
- `/Users/davec/.hermes-agent-local`
- `/Users/davec/.hermes-fresh`
- `/Users/davec/.hermes_backups`

_Importance: 3 · Confidence: 1_
