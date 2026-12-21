---
type: CommandRun
title: Inspect user, working directory, hermes env, and plugins
description: Terminal check of whoami, pwd, ~/.hermes/.env, and hermes plugins list
resource: agentmemory://observation/obs_mudtl0c5_2fc74ff216eb
tags: ["terminal command execution", "hermes CLI plugins", "browser automation plugins", "commandrun"]
timestamp: 2026-09-23T08:07:09.553464+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command to verify the current user, working directory, presence of the hermes environment file, and the list of installed hermes plugins. This establishes environment context and shows that browser automation plugins such as browser-browser-use are available, with browser-browser-use currently enabled.

## Facts
- whoami returned: davec
- pwd is: /Volumes/davec
- /Users/davec/.hermes/.env exists, size 25611 bytes, mode -rw-------
- hermes plugins list shows bundled plugins including browser-browser-use (enabled, v1.0.0), browser-browserbase (disabled), browser-firecrawl (disabled), chronos (not enabled)

## Concepts
- terminal command execution
- hermes CLI plugins
- browser automation plugins

## Files
- `/Users/davec/.hermes/.env`

_Importance: 4 · Confidence: 1_
