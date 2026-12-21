---
type: Error
title: Skill creation rejected: description exceeds 60-char limit
description: macos-memory-optimization skill not created due to over-long description
resource: agentmemory://observation/obs_mt5l1e7h_90231f6ec38f
tags: ["skill creation", "skill description budget", "macOS memory optimization", "osascript app quitting", "launchctl gateway guard", "vm_stat memory parsing", "Ollama launchd service", "error"]
timestamp: 2026-08-23T09:06:05.736223+00:00
source: agentmemory
session_id: 20260823_033321_4f95ae
importance: 5
confidence: 1
---
# Summary

The agent attempted to create a macOS memory-optimization skill capturing validated osascript app-quit techniques, vm_stat parsing gotchas, and the launchctl gateway-guard pitfall. The call was rejected because the YAML front-matter description was 92 characters, exceeding the 60-character budget enforced for new skills. The skill must be rewritten with a one-sentence, trigger-first description under 60 chars, with remaining detail kept in the body.

## Facts
- skill_manage action=create, category=macos, name=macos-memory-optimization failed
- Error: description was 92 chars; new skills must fit a 60-char system-prompt budget
- Description format rule: one sentence, trigger first, ends with a period; skill index truncates anything longer to 57 chars + '...', destroying routing signal
- Remedy indicated: shorten description, move detail into the skill body
- Intended content covered: quitting idle GUI apps over SSH via osascript, protecting Hermes and Finder, escalating to kill -9 after ~8s
- Memory proxy: parse vm_stat free/inactive/purgeable pages, strip trailing '.' from $NF, multiply by sysctl -n hw.pagesize
- Documented pitfall: gateway static content guard refuses scripts containing launchctl bootout/unload/load/bootstrap, even in unreachable dry-run branches
- Ollama RAM owned by launchd job net.polymicro.ollama (KeepAlive=true) holding llama-server; ollama stop only unloads CLI-loaded models
- Never target ai.hermes.* / hermes launchd jobs; add hostname guard (e.g. *mini*) to destructive remote scripts
- Planned skill files: references/launchctl-guard-and-ollama.md and scripts/suspend-mini.sh (template, pure-osascript, working --dry-run)

## Concepts
- skill creation
- skill description budget
- macOS memory optimization
- osascript app quitting
- launchctl gateway guard
- vm_stat memory parsing
- Ollama launchd service

## Files
- `references/launchctl-guard-and-ollama.md`
- `scripts/suspend-mini.sh`

_Importance: 5 · Confidence: 1_
