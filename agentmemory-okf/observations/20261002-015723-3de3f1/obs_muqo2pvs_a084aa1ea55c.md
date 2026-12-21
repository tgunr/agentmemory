---
type: CommandRun
title: Diagnose pyenv PATH, gateway plist, launcher venv, and orphaned scripts
description: Read-only investigation of Hermes gateway LaunchAgent and pyenv console scripts
resource: agentmemory://observation/obs_muqo2pvs_a084aa1ea55c
tags: ["launchd LaunchAgent plist", "pyenv PATH shadowing", "Python venv isolation (-I mode)", "orphaned console scripts", "launchctl print status", "HERMES_HOME environment variable", "commandrun"]
timestamp: 2026-10-02T07:53:58.406394+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 6
confidence: 1
---
# Summary

Investigated the Hermes gateway LaunchAgent's environment and launcher to determine whether its exit status 75 is caused by pyenv or a stale install. The plist PATH explicitly includes pyenv/bin, but the launcher is a self-contained venv wrapper using Python 3.14.7 in isolated mode, so the gateway does not rely on pyenv; meanwhile the backfill watcher does call bare `python3`, making it PATH-sensitive. All four tested pyenv 3.13.2 console scripts (black, fastapi, hermes, ezdxf) are orphaned and broken, and the launchctl query returned no state/pid, leaving the 75 status unresolved.

## Facts
- Gateway plist (~/Library/LaunchAgents/ai.hermes.gateway.plist) PATH contains pyenv: starts with "pyenv/bin:/usr/sbin:/Users/davec/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/sbin:/Users/davec/.lmstudio/bin:/Applications/OpenWarp.app/Contents/Resources/bin"; PATH has pyenv = True.
- HERMES_HOME = /Users/davec/.hermes.
- Gateway launcher ~/.hermes/hermes-agent/.hermes/bin/hermes has shebang #!/bin/sh and execs /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3 -I (isolated mode, pops PYTHONHOME) — it is a venv-isolated launcher, not pyenv-dependent.
- launchctl print gui/<uid>/ai.hermes.gateway returned empty state/pid/runs — no matching fields or service not currently loaded; status 75 cannot be confirmed as a current fault from this output.
- Backfill watcher ~/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh line ~45 calls plain `python3 "$CLEANER" "$DB"` after DEBOUNCE sleep, so it depends on whatever python3 resolves in the venv PATH.
- Orphaned pyenv 3.13.2 console scripts in ~/.pyenv/versions/3.13.2/bin: black, fastapi, hermes, ezdxf ALL report BROKEN (orphaned) when run.

## Concepts
- launchd LaunchAgent plist
- pyenv PATH shadowing
- Python venv isolation (-I mode)
- orphaned console scripts
- launchctl print status
- HERMES_HOME environment variable

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`
- `~/.hermes/hermes-agent/.hermes/bin/hermes`
- `~/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh`
- `~/.pyenv/versions/3.13.2/bin`

_Importance: 6 · Confidence: 1_
