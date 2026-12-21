---
type: Search
title: Located mini-suspend memory management scripts and related config
description: Search of /Users/davec/.hermes for memory optimization and mini-suspend references returned 19 matches
resource: agentmemory://observation/obs_mvf29c3p_4e2ac14109f2
tags: ["mini-suspend", "memory pressure recovery", "macOS RAM management", "mini.local", "Ollama", "multi-machine sync", "TurboQuant", "SSH GUI app quitting", "search"]
timestamp: 2026-10-19T09:37:29.985676+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 6
confidence: 1
---
# Summary

The search mapped the agent's memory-pressure recovery workflow, centered on /mini-suspend and /mini-restore scripts that free RAM on the remote mini.local host by quitting selected GUI apps and stopping Ollama. Important constraints are that the script only runs on mini.local and that SSH invocation of /mini-suspend fails, so recovery must be done locally. This matters because the same ~/.hermes directory must be synced by layer rather than wholesale to avoid overwriting machine-specific memory and runtime state.

## Facts
- Search pattern was maximi[sz]e memory|minimi[sz]e resource|memory.*mac|mini-suspend across /Users/davec/.hermes with limit 50 and content output; total_count 19.
- /Users/davec/.hermes/memories/MEMORY.md line 15 states mini-suspend closes foreground GUI apps while real memory consists of ~9GB wired plus ~540MB gateway plus daemons.
- MEMORY.md lists safe background apps to quit for RAM: Google Drive, CleanShot X, ScreenFloat, Dropzone 5, PopClip, Paletro, Supercharge, Typinator, Hazel, Raycast, Paste.
- MEMORY.md warns to kill by exact PID only and never use pkill -f in a loop because it self-matches loop argv and can kill SSH.
- /Users/davec/.hermes/scripts/mini-suspend.sh is the RAM-free script; its header says it quits apps and stops Ollama for maximum memory and supports --dry-run to print the plan without changes.
- mini-suspend.sh uses STATE_FILE="$HOME/.hermes/mini-suspend-state.txt" and refuses to run unless current host is mini.local, exiting 2 otherwise.
- /Users/davec/.hermes/config.yaml lines 940-941 define a mini-suspend command: bash ~/.hermes/scripts/mini-suspend.sh.
- /Users/davec/.hermes/scripts/mini-restore.sh relaunches GUI apps that /mini-suspend quit and shares the same state file ~/.hermes/mini-suspend-state.txt.
- /Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md line 83 says to use /mini-suspend on the Mini if manual RAM freeing is needed, and line 150 notes /mini-suspend over SSH returns exit 255 because its osascript GUI-quit needs something unavailable over SSH.
- /Users/davec/.hermes/skills/mlops/tq-serve-debug/references/memory-pressure-recovery.md line 64 mentions freeing RAM with /mini-suspend ON the machine if a model wedges again under load.
- /Users/davec/.hermes/skills/hermes-multi-machine-sync/SKILL.md line 8 says to sync by layer rather than mirroring ~/.hermes wholesale because a full mirror clobbers machine-specific state such as memory, sessions, and OS-bound MCP servers.
- /Users/davec/.hermes/skills/hermes-multi-machine-sync/references/slash-command-sync.md line 17 states commands including tq*, mini-suspend, am, action, and reset are never exported.
- /Users/davec/.hermes/skills/autonomous-ai-agents/cross-profile-skills/SKILL.md line 66 describes /Users/davec/.hermes/config.yaml as global config for the desktop app and default gateway, listing many skills including agentmemory standalone, comfyui, desktop-commander, git, basic-memory, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, docmost, zen, and ollama-router.
- A TurboQuant batch transfer example references a /mini-suspend or similar command and discusses sequencing with /tq14, /tq27, /tq08, /tq-stop, tq_switch.sh, and mini-suspend.

## Concepts
- mini-suspend
- memory pressure recovery
- macOS RAM management
- mini.local
- Ollama
- multi-machine sync
- TurboQuant
- SSH GUI app quitting

## Files
- `/Users/davec/.hermes/memories/MEMORY.md`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/scripts/mini-suspend.sh`
- `/Users/davec/.hermes/scripts/mini-restore.sh`
- `/Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md`
- `/Users/davec/.hermes/skills/mlops/tq-serve-debug/references/memory-pressure-recovery.md`
- `/Users/davec/.hermes/skills/hermes-multi-machine-sync/SKILL.md`
- `/Users/davec/.hermes/skills/hermes-multi-machine-sync/references/slash-command-sync.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/cross-profile-skills/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/session-organization/references/turboquant-batch-transfer-example.md`

_Importance: 6 · Confidence: 1_
