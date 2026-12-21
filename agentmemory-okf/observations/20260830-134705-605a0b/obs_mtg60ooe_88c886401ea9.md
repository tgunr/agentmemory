---
type: FileRead
title: Read ZSH common init configuration
description: Central ZSH startup file sourcing history, completion, aliases, env, Git, ZFS, network, file utils, MCP, terminal, keys, prompt, and memory modules.
resource: agentmemory://observation/obs_mtg60ooe_88c886401ea9
tags: ["ZSH startup configuration", "shell history management", "zsh completion compinit", "key bindings", "modular shell sourcing", "unified memory sync", "MCP server configuration", "environment variables", "fileread"]
timestamp: 2026-08-30T18:51:06.345666+00:00
source: agentmemory
session_id: 20260830_134705_605a0b
importance: 3
confidence: 1
---
# Summary

The read shows init.zsh is the shared ZSH startup entry point that configures history and completion, then conditionally sources modular files. The duplicate env.zsh load and keys.zsh inclusion are notable for startup order and sensitive configuration handling. This helps map how shell features, memory sync, MCP, and environment variables are wired together.

## Facts
- Read /Users/davec/.startup/zsh/common/init.zsh: 69 lines, 2624 bytes, non-binary and non-image content.
- Initializes with echoIfDebug and increments SHLVL, then decrements SHLVL at the end.
- Configures history with HISTFILE=${ZSH_CACHE_DIR}/.zsh_history, HISTSIZE=10000, SAVEHIST=20000, HIST_STAMPS=yyyy-mm-dd_HHMM:SS:, and HISTCHARS='!^#'.
- Sets zsh options extendedhistory, histignorealldups, histnofunctions, SHARE_HISTORY, APPEND_HISTORY, and INC_APPEND_HISTORY.
- Uses bindkey -e for Emacs key bindings, autoloads compinit, and runs compinit -d "${ZSH_CACHE_DIR}/.zcompdump-${HOST}".
- Conditionally sources existing files from $HOME/.startup/zsh/common/: aliases.zsh, functions.zsh, env.zsh, sync-startup.zsh, memory-search.zsh, git.zsh, zfs.zsh, network.zsh, file_utils.zsh, mcp_servers.zsh, terminal.zsh, keys.zsh, and prompt.zsh.
- env.zsh is sourced twice, at lines 37 and 61.
- Comments indicate sync-startup.zsh loads a unified memory system from feature/unified-memory-sync, and env.zsh provides variables such as QDRANT_URL.
- keys.zsh is loaded for API keys and sensitive information, but no key values are present in the output.

## Concepts
- ZSH startup configuration
- shell history management
- zsh completion compinit
- key bindings
- modular shell sourcing
- unified memory sync
- MCP server configuration
- environment variables

## Files
- `/Users/davec/.startup/zsh/common/init.zsh`

_Importance: 3 · Confidence: 1_
