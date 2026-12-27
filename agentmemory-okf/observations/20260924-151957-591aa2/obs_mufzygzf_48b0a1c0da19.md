---
type: discovery
title: SSH terminal backend env vars and bashrc pitfalls
description: Skill loaded for troubleshooting Hermes SSH terminal and execute_code terminal errors
resource: agentmemory://observation/obs_mufzygzf_48b0a1c0da19
tags: ["Hermes SSH terminal backend", "TERMINAL_SSH environment variables", "~/.hermes/.env configuration", "bash login shell", "zsh-only bashrc init", "pyenv init and virtualenv-init", "remote file editing via heredoc", "discovery"]
timestamp: 2026-09-24T20:41:07.703469+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 5
confidence: 1
---
# Summary

Loaded the hermes-ssh-terminal skill to troubleshoot SSH backend terminal errors. It explains that SSH backend configuration belongs in ~/.hermes/.env as environment variables and that zsh-only bashrc init can pollute bash login-shell output, requiring a shell check, restart, and heredoc-based remote edits.

## Facts
- The hermes-ssh-terminal skill states the SSH terminal backend reads environment variables from ~/.hermes/.env, not nested YAML such as terminal.ssh.* in ~/.hermes/config.yaml.
- Example settings are TERMINAL_SSH_HOST=192.168.88.7, TERMINAL_SSH_USER=davec, TERMINAL_SSH_KEY=~/.ssh/id_ed25519, and optional TERMINAL_SSH_PORT=22.
- Setting terminal.ssh.host or terminal.ssh.user in config.yaml does nothing for this backend; the terminal section only honors backend, cwd, and timeout.
- Env vars are read at process start, so after editing ~/.hermes/.env restart Hermes with quit/reopen or hermes restart; otherwise the running process keeps erroring.
- Verify from a local terminal, not the in-chat terminal, with ssh -o BatchMode=yes davec@192.168.88.7 echo OK; OK means host reachable and key authorized.
- SSH connects but commands may return exit 255 with shell-init syntax errors or polluted output; the backend spawns a bash login shell, and zsh-only init in ~/.bashrc such as eval "$(pyenv virtualenv-init -)" can emit syntax errors mentioning precmd_functions[(r)] and pollute output, even when the command still exits 0.
- Fix by guarding zsh-only init behind a shell check: export PYENV_ROOT and PATH, run eval "$(pyenv init --path)", and only run eval "$(pyenv virtualenv-init -)" inside a case "$SHELL" in *zsh) branch.
- Edit remote ~/.bashrc with a python3 heredoc over SSH; avoid patch or write_file if the remote FS is the SSH backend because the patch post-write hash check can fail.
- Confirm with bash -lc 'echo BASHRC_CLEAN' on the remote; the in-chat terminal may still echo the old error until Hermes restarts because it caches the rc snapshot at SSH connect.

## Concepts
- Hermes SSH terminal backend
- TERMINAL_SSH environment variables
- ~/.hermes/.env configuration
- bash login shell
- zsh-only bashrc init
- pyenv init and virtualenv-init
- remote file editing via heredoc

## Files
- `~/.hermes/.env`
- `~/.hermes/config.yaml`
- `~/.bashrc`

_Importance: 5 · Confidence: 1_
