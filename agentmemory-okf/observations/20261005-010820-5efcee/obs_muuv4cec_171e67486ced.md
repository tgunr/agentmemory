---
type: file_write
title: Wrote zsh alias/autojump probe script probe3.sh
description: Diagnostic script to inspect zsh aliases and autojump sourcing behavior
resource: agentmemory://observation/obs_muuv4cec_171e67486ced
tags: ["zsh aliases", "autojump", "emulate sh", "shell probe script", "interactive zsh diagnostics", "sheldon plugin manager", "file_write"]
timestamp: 2026-10-05T06:22:16.257184+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

Wrote a diagnostic zsh probe script to /tmp/hermes-verify-aj/probe3.sh to investigate alias/function conflicts for autojump's `j` command. The script dumps aliases, checks `whence -w` for j/jo, tests sourcing autojump.zsh under `emulate -L sh`, and runs it in an interactive zsh with noisy output filtered. This is verification tooling supporting a sheldon/autojump configuration check.

## Facts
- Created /tmp/hermes-verify-aj/probe3.sh (877 bytes); resolved path /private/tmp/hermes-verify-aj/probe3.sh (macOS /tmp symlink); parent directories created.
- Write verified successfully; lint skipped because no linter is configured for .sh files.
- Script is a #!/bin/zsh script that first writes $HOME/.zprobe2.zsh using a quoted heredoc ('EOF').
- Probe sections: print all aliases (alias | head -60); grep aliases matching (j|jo|jc|jco|autojump); inspect functions/definitions named j and jo via whence -w.
- Includes an "emulate-sh test" that runs emulate -L sh then sources /Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh (piped to head -3) and prints EMULATE_SH_DONE.
- Runs the generated file with /bin/zsh -i -c 'source $HOME/.zprobe2.zsh', filtering noisy lines (inet/DISPLAY/conda/SSH tunnel warnings/etc.) and limiting output to 70 lines.
- Purpose appears to be verifying whether autojump's zsh script defines the `j` alias or function and how it behaves under emulate sh versus interactive zsh.

## Concepts
- zsh aliases
- autojump
- emulate sh
- shell probe script
- interactive zsh diagnostics
- sheldon plugin manager

## Files
- `/tmp/hermes-verify-aj/probe3.sh`
- `/private/tmp/hermes-verify-aj/probe3.sh`
- `$HOME/.zprobe2.zsh`
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`

_Importance: 4 · Confidence: 1_
