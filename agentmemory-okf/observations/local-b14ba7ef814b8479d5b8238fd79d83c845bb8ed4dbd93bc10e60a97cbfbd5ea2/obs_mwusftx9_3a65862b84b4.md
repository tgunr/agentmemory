---
type: FileRead
title: Read Hermes MEMORY.md persistent memory file
description: /Users/davec/.hermes/memories/MEMORY.md — top-level agent memory
resource: agentmemory://observation/obs_mwusftx9_3a65862b84b4
tags: ["Hermes memory", "multi-machine setup", "non-destructive CAD workflow", "MCP reload", "launchd service management", "fileread"]
timestamp: 2026-11-24T14:26:38.013922+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

Read the persistent Hermes memory file containing cross-machine setup, user preferences, secrets handling, service management, and tooling conventions. Content was truncated mid-sentence at the macOS launchctl note. These facts inform agent behavior across mini/pro/pve hosts.

## Facts
- Hermes 2-Mac setup: GUI viewer on pro.local; agent runtime on mini.local (32GB); gateway (~540MB) on mini — do not kill, restart via launchctl.
- LOCAL APFS /Volumes/AI and /Volumes/work accessible only via INTERACTIVE tab.
- Non-destructive CAD rule: never overwrite SCAD/STL originals; always create new variant file (e.g. part_variant.scad).
- User on Mac + Linux/pve.local; optimizes token/cost; uses Kilo/VS Code slash commands (~/.config/kilo/command/) and wants Hermes parity; slash commands must work in chat UI.
- Secrets: cleartext in local env files/working dir OK on single-user Mac; TUI OK; scrub only what leaves machine (push/PR).
- Ollama on mini served by com.davec.ollama-lan launchd agent (net.polymicro.ollama disabled); start-ollama.sh must end with plain `exec ollama serve ...` (no trailing &).
- CODE patch requires restart; Hermes desktop projects in ~/.hermes/projects.db (sqlite); desktop_project tool has no rename (edit name+slug in DB).
- davec is passwordless sudo.
- mini-suspend: safe RAM-reclaim background apps listed; kill by exact PID only, never `pkill -f` in a loop (self-matches SSH).
- hermes-agent live branch is `local` on mini; desktop rebuild = `cd apps/desktop && npm run pack`.
- himalaya exact-day uses `envelope list --account default date <yyyy-mm-dd>`; `after <date>` is strictly-after; IMAP may return 0 rows (retry); last-run marker ~/.hermes/email-triage-lastrun.txt (UTC).
- Desktop MCP + agent read HERMES_HOME/config.yaml (root, not profiles subpath); MCP reload via `/reload-mcp now` in chat.
- pve.local LLM: llama.cpp 127.0.0.1:8080, CPU-only, n_ctx 131072, Qwen2.5-14B q4_K_M.
- Abacus.ai: ABACUS_API_KEY (s2_ prefix) in Hermes dotenv + Notes "AI/API Keys"; endpoint https://api.abacus.ai/api/v1/, header apiKey; projects incl. "AI Vault", "chatllm-teams".
- pro.local mounts 10 SAMBA shares via ~/bin/mount-samba-shares.sh LaunchAgent (literal IP 10.1.2.1); ~/sources → /Volumes/alpha/sources; shared-skills mirror at ~/.hermes/shared-skills (rsync from SAMBA, LaunchAgent com.davec.hermes-shared-skills-sync).
- macOS: `launchctl bootstrap gui/501` fails 125 / legacy `load` (truncated tail).

## Concepts
- Hermes memory
- multi-machine setup
- non-destructive CAD workflow
- MCP reload
- launchd service management

## Files
- `/Users/davec/.hermes/memories/MEMORY.md`

_Importance: 5 · Confidence: 1_
