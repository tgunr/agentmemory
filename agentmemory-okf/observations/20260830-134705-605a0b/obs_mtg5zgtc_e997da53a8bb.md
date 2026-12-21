---
type: FileRead
title: Read tail of ~/.zshrc: zoxide completion helper functions
description: Read lines 501-515 of ~/.zshrc (file has 515 lines, 15568 bytes)
resource: agentmemory://observation/obs_mtg5zgtc_e997da53a8bb
tags: ["zsh configuration (.zshrc)", "zoxide shell integration", "zle widgets and key bindings", "zsh completion (compdef)", "别名绕过反斜杠 / alias bypass with backslash", "fileread"]
timestamp: 2026-08-30T18:50:09.499237+00:00
source: agentmemory
session_id: 20260830_134705_605a0b
importance: 2
confidence: 1
---
# Summary

The agent read the final 15 lines of ~/.zshrc to inspect the zsh configuration. The tail contains the end of zoxide's zsh completion integration — a widget helper using zle accept-line/reset-prompt and a guarded compdef registration — followed by the standard comment telling users to run `eval "$(zoxide init zsh)"`. This confirms zoxide completion code is present in the shell config, though the actual init/eval line was not visible in this range.

## Facts
- ~/.zshrc has 515 total lines and is 15568 bytes; read was not truncated
- Lines 501-509 close the __zoxide_z_complete_helper function: it calls zle accept-line when a condition holds, otherwise zle reset-prompt
- Line 506 registers the widget with `\builtin zle -N __zoxide_z_complete_helper`
- Line 508 conditionally binds completion: `[[ "${+functions[compdef]}" -ne 0 ]] && \compdef __zoxide_z_complete z`
- Lines 511-515 are a comment block instructing to add `eval "$(zoxide init zsh)"` to ~/.zshrc to initialize zoxide
- Backslash prefixes (\builtin, \compdef) are used to bypass aliases in the shell config

## Concepts
- zsh configuration (.zshrc)
- zoxide shell integration
- zle widgets and key bindings
- zsh completion (compdef)
- 别名绕过反斜杠 / alias bypass with backslash

## Files
- `~/.zshrc`

_Importance: 2 · Confidence: 1_
