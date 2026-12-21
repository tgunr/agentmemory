---
type: file_write
title: Created macos-memory-optimization skill
description: Skill saved to macOS skills directory with lint warnings about missing metadata and a dangling reference
resource: agentmemory://observation/obs_mt5l1s9j_eb79150afd74
tags: ["macOS memory optimization", "osascript GUI app quitting", "launchctl blocked from Hermes gateway", "Ollama launchd service management", "vm_stat parsing", "Hermes skill authoring", "host guard for destructive remote scripts", "file_write"]
timestamp: 2026-08-23T09:06:23.957268+00:00
source: agentmemory
session_id: 20260823_033321_4f95ae
importance: 7
confidence: 1
---
# Summary

A new skill was created to reclaim RAM on a Mac backend by quitting idle GUI apps over SSH while protecting the Hermes and Finder processes. The skill documents a validated osascript workflow plus a critical constraint: launchctl service management is blocked from the Hermes gateway, so Ollama can only be freed by the user from a separate interactive terminal. The creation succeeded but lint findings remain for missing skill metadata and a dangling reference file.

## Facts
- Created skill 'macos-memory-optimization' in category 'macos'; returned path 'macos/macos-memory-optimization' and SKILL.md at /Users/davec/.hermes/skills/macos/macos-memory-optimization/SKILL.md.
- Core technique: list GUI apps over SSH with osascript via 'tell application "System Events" to get name of (processes whose background only is false)', quit each app except protected Hermes and Finder, and escalate to kill by PID then kill -9 after about 8 seconds if an app ignores quit to avoid hanging on unsaved-document dialogs.
- vm_stat memory parsing gotcha: values carry a trailing dot (for example 525030.) which breaks bash arithmetic; take the last field and strip it with ${var%.*} before arithmetic, otherwise 0.0 GiB can be reported from a non-numeric token.
- launchctl bootout, unload, load, or bootstrap is refused by the Hermes gateway's static content guard even in a never-executed --dry-run branch, with an error saying the command cannot restart or stop the gateway and to run hermes gateway restart from a separate shell; three blocked runs were observed in one session.
- Ollama GUI server runs under launchd job net.polymicro.ollama with KeepAlive=true and owns a multi-GB llama-server; freeing it requires launchctl bootout, which is blocked, so the user must stop it from an interactive terminal outside the gateway. Never target ai.hermes.* or hermes launchd jobs to avoid killing the gateway.
- Add a host guard refusing to run destructive remote scripts unless hostname matches the intended target such as *mini*; before stopping Ollama, confirm the active backend does not use local Ollama, since the observed Hermes session used the remote Nous provider hy3:free.
- Skill references scripts/suspend-mini.sh as a pure-osascript, guard-safe template with working --dry-run and references/launchctl-guard-and-ollama.md for probe transcript and observed launchd labels, but that reference file does not yet exist.
- Lint warnings: missing frontmatter version, author, license, and metadata.hermes.tags/related_skills, plus a dangling reference to references/launchctl-guard-and-ollama.md.

## Concepts
- macOS memory optimization
- osascript GUI app quitting
- launchctl blocked from Hermes gateway
- Ollama launchd service management
- vm_stat parsing
- Hermes skill authoring
- host guard for destructive remote scripts

## Files
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/SKILL.md`
- `macos/macos-memory-optimization`

_Importance: 7 · Confidence: 1_
