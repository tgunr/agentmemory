---
type: FileRead
title: Read Hermes MEMORY.md (desktop profile)
description: Central user memory file with environment, preferences, and operational rules
resource: agentmemory://observation/obs_mxvvmx5p_00c720e19290
tags: ["Hermes memory", "non-destructive file creation", "CAD SCAD STL variant", "SAMBA mount", "launchctl headless", "compaction fast-jev", "MCP reload", "slash commands", "fileread"]
timestamp: 2026-12-20T13:23:36.155616+00:00
source: agentmemory
session_id: local-0431d71e1b9f437d09c31af2d93e60fcb96b11949d1882f96dd3b31c4b72efa7
importance: 8
confidence: 1
---
# Summary

MEMORY.md is the central user memory for the Hermes desktop profile, capturing a dense set of environment facts, operational rules, and preferences across the 2-Mac setup (pro.local GUI + mini.local runtime). Key rules include non-destructive CAD file creation, exact-PID process killing, headless launchctl usage, and root config.yaml as the live MCP config. The file was read in full and contains additional profile consolidation notes beyond the captured facts.

## Facts
- Hermes 2-Mac: viewer=pro.local (GUI); agent runtime on mini.local (32GB); gateway ~540MB on mini — restart via launchctl, never kill
- Non-destructive CAD rule: modifying SCAD/STL must create new variant file (part_variant.scad), never overwrite original
- davec in sudoers without password; secrets OK in cleartext local env files, scrub only before push/PR
- CAD file creation preference permanent; print queue/slicer profiles tied to old filenames
- Code patch requires restart (stale .pyc mtime proves it); desktop Projects in ~/.hermes/projects.db (sqlite), no rename tool — edit name+slug in DB
- mini-suspend RAM recovery: kill only exact PIDs of safe apps (Google Drive, CleanShot X, ScreenFloat, Dropzone 5, PopClip, Paletro, Supercharge, Typinator, Hazel, Raycast, Paste); never pkill -f in loop
- hermes-agent live branch is `local` (tracks origin/local); desktop rebuild = cd apps/desktop && npm run pack
- himalaya: envelope list --account default date = exact-day reliable; accounts default=iCloud davec@mac.com (EMAIL_PASSWORD), gmail=davec@carltontc.com (GMAIL_APP_PW); polymicro.net dead
- Desktop MCP + agent read HERMES_HOME/config.yaml (root, not profiles subpath); MCP reload via /reload-mcp now in chat
- Abacus.ai API: ABACUS_API_KEY (s2_) in dotenv + Notes; api.abacus.ai/api/v1/, header apiKey; projects AI Vault, chatllm-teams
- Pro.local mounts 10 SAMBA shares via ~/bin/mount-samba-shares.sh (IP 10.1.2.1); ~/sources → /Volumes/alpha/sources; shared-skills mirror at ~/.hermes/shared-skills via rsync LaunchAgent
- macOS headless launchctl: use bootstrap user/$(id -u) <plist>, not gui/501; stop manual daemon first
- Compaction: engine=fast-jev (prune-only, 25K state cap); summary engine google/gemini-3.6-flash on 1M windows; kilo-auto/small 262K
- ~/projects symlink to /Volumes/projects SAMBA: keep venvs/build dirs off it (use ~/.venvs); run scripts as bash x.sh (shebang exec fails)
- User optimizes token/cost via prompt-driven reconfig (model + MCP toggle); wants measured savings via hermes mcp test tool counts; Kilo/VS Code slash commands parity; slash commands must work in chat UI

## Concepts
- Hermes memory
- non-destructive file creation
- CAD SCAD STL variant
- SAMBA mount
- launchctl headless
- compaction fast-jev
- MCP reload
- slash commands
- token cost optimization

## Files
- `/Users/davec/.hermes/profiles/desktop/memories/MEMORY.md`

_Importance: 8 · Confidence: 1_
