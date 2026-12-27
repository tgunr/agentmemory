---
type: CommandRun
title: Searched Hermes CLI for vault and YouTube references
description: Ran five shell greps/ls via execute_code; no errors or YouTube kanban hits.
resource: agentmemory://observation/obs_mxym65ru_a13b472f4614
tags: ["Hermes Agent CLI", "hermes vault", "vault.py", "YouTube content integration", "skills directory", "Kanban database search", "commandrun"]
timestamp: 2026-12-22T11:21:56.154365+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The agent probed Hermes tooling for vault and YouTube integration to locate relevant implementations and configuration. It found vault files in the hermes_cli package and only a YouTube-content skill entry in config.yaml, with no YouTube hits in the kanban boards.

## Facts
- execute_code completed successfully with exit_code 0 and 1430 bytes of stdout across 5 shell commands.
- The observation reported duration_ms 7241, with an inner terminal runtime of 1.79s.
- No matches for google-ai-ultra, browser_vault, or vault were found in ~/.hermes/hermes-agent/hermes_cli/commands.py.
- Files containing 'hermes vault' in ~/.hermes/hermes-agent/hermes_cli/*.py are /home/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py and /home/davec/.hermes/hermes-agent/hermes_cli/vault.py.
- The only YouTube reference found was /home/davec/.hermes/config.yaml:1105 containing '- youtube-content'; ~/.hermes/.env had no YouTube match.
- The skills listing showed AGENTS.md and directories: apple, autonomous-ai-agents, creative, devops, email, index-cache, media, note-taking, productivity, research, social-media, software-development, and web.
- Searching ~/.hermes/kanban/boards/*/*.db for 'youtube' returned no output.

## Concepts
- Hermes Agent CLI
- hermes vault
- vault.py
- YouTube content integration
- skills directory
- Kanban database search

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/vault.py`
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/.env`
- `/home/davec/.hermes/hermes-agent/skills/`

_Importance: 4 · Confidence: 1_
