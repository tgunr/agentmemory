---
type: CommandRun
title: Diagnose zsh parsing and sourcing of autojump.zsh
description: Checked /bin/zsh 5.9 against Sheldon-managed autojump.zsh and looked for duplicate installs.
resource: agentmemory://observation/obs_muuutcbn_34d07e4836a4
tags: ["zsh syntax checking", "autojump shell integration", "zsh sourcing", "Homebrew autojump", "commandrun"]
timestamp: 2026-10-05T06:13:42.945177+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

A diagnostic command verified that the Sheldon-managed autojump.zsh is syntactically valid and sourceable by /bin/zsh 5.9. It also searched for duplicate autojump installations, finding none in the checked Homebrew/system locations. The exit code 1 came from the final directory check, not from the zsh parse or source test.

## Facts
- /bin/zsh is version 5.9 (arm64-apple-darwin26.0).
- zsh -n on ~/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh exited 0, indicating valid syntax.
- Sourcing that autojump.zsh in /bin/zsh printed SOURCED_OK and completed.
- No other autojump.zsh copies were reported in checked locations including ~/.autojump/bin, /opt/homebrew/Cellar/autojump/*/share/autojump, /opt/homebrew/share, and /usr/local/share.
- /opt/homebrew/Cellar/autojump* does not exist, and the command exited 1 due to that final ls.
- The command initially required user approval because a security scan flagged a high-risk nested executable body that could not be resolved; the user approved it.

## Concepts
- zsh syntax checking
- autojump shell integration
- zsh sourcing
- Homebrew autojump

## Files
- `~/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`

_Importance: 4 · Confidence: 1_
