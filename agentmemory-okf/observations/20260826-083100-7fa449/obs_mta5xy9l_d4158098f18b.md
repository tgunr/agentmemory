---
type: file_edit
title: Documented pkill -f self-kill trap and Hermes gateway protections
description: Updated macOS memory optimization skill with process-killing pitfalls and RAM-sink guidance
resource: agentmemory://observation/obs_mta5xy9l_d4158098f18b
tags: ["pkill -f self-match trap", "pgrep -x exact process matching", "macOS memory optimization", "Hermes gateway protection", "launchd job filtering", "Ollama suspend", "swap and wired memory pressure", "file_edit"]
timestamp: 2026-08-26T14:02:21.749934+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 8
confidence: 1
---
# Summary

The skill update records a recurring macOS automation failure where pkill -f in a kill loop terminates the operator's SSH shell instead of the target apps. It also clarifies that background login-item helpers are not the real RAM problem and that the Hermes gateway and Ollama suspend/reboot are the relevant levers for freeing memory.

## Facts
- Patched /Users/davec/.hermes/skills/macos/macos-memory-optimization/SKILL.md, replacing the launchd-only warning with expanded guidance before the Host guard section.
- Documented that pkill -f PATTERN matches full command lines, including the killing bash -c loop's own argv, so it can kill the parent SSH shell and hang until terminal timeout exit 255 with no output; this happened 3 times in one session.
- Safe alternatives are pgrep -x for exact process names, or capturing explicit PIDs outside the killing loop, such as via osascript unix id of processes whose name is X; never use pkill -f or pgrep -f in the same shell doing the killing when the pattern appears in that shell's command line.
- Symptom: a batch pkill -f prints killed for the loop's own process, then the next pkill produces no output and the command times out; the killed line is loop suicide, not a real kill.
- On a 32 GB mini, memory pressure is dominated by about 9 GB wired, about 14 GB swap in use, and about 540 MB for the Hermes gateway, which must stay; other daemons are roughly 200-250 MB each.
- Quitting login-item helpers such as CleanShot X, Paste, PopClip, Hazel, Raycast, Dropzone, Supercharge, Typinator, ScreenFloat, and Google Drive frees only about 150 MB total and they auto-relaunch; include for hygiene but do not expect meaningful RAM back.
- Actual levers are mini-suspend.sh --ollama to stop Ollama's multi-GB server and reboot to clear swap and wired growth; background-app quitting alone is not enough headroom for a 27B model.
- Hermes gateway process is /opt/homebrew/Caskroom/miniconda/base/bin/python3.13 -m tui_gateway.entry, about PID 31753 and 540 MB RSS under a conda launcher; exclude tui_gateway, hermes, and conda.*python.*tui matches because killing it ends the agent session.
- mini-suspend.sh has a PROTECTED set for the GUI side; add a name-pattern guard if scripting PID-based kills, and never target ai.hermes.* or hermes launchd jobs.

## Concepts
- pkill -f self-match trap
- pgrep -x exact process matching
- macOS memory optimization
- Hermes gateway protection
- launchd job filtering
- Ollama suspend
- swap and wired memory pressure

## Files
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/SKILL.md`

_Importance: 8 · Confidence: 1_
