---
type: CommandRun
title: Git diff shows $1/$@ placeholder substitution added to cli.py
description: Ran git diff --stat and git diff cli.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt4i6jbr_57c042cf42e7
tags: ["shell placeholder substitution", "shlex.quote", "quick commands", "config.yaml", "commandrun"]
timestamp: 2026-08-22T14:58:20.627910+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A terminal command inspected uncommitted changes in the hermes-agent repository. The cli.py modification ensures user-provided arguments replace $1/$@ placeholders in configured shell commands before execution, properly quoted via shlex.quote() to avoid nested quoting issues, covering both quoted and unquoted placeholder forms. Related changes also appear in gateway/run.py and tui_gateway/methods_tools.py.

## Facts
- 3 files changed: cli.py (+22), gateway/run.py (+17), tui_gateway/methods_tools.py (+21/-1); 60 insertions, 1 deletion total
- cli.py change substitutes $1/$@ placeholders with user-provided args in quick commands before shell execution
- Substitution handles quoted forms ("$1", "'$1'", "$@", "'$@'") and bare ($1, $@) using shlex.quote()
- shell=True is intentional because quick_commands are user-defined shell snippets from config.yaml

## Concepts
- shell placeholder substitution
- shlex.quote
- quick commands
- config.yaml

## Files
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/gateway/run.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
