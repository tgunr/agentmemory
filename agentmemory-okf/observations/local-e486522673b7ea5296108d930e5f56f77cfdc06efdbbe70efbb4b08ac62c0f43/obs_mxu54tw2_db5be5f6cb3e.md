---
type: CommandRun
title: Batch path migration in Hermes scripts ($HOME/data/okf → ~/data/okf)
description: Ran Python/heredoc to normalize path references across 10 Python files and 2 shell scripts under ~/.hermes/scripts, then verified with py_compile and bash -n
resource: agentmemory://observation/obs_mxu54tw2_db5be5f6cb3e
tags: ["path normalization / path refactoring", "Python script batch editing", "shell script maintenance", "OKF to agentmemory migration", "commandrun"]
timestamp: 2026-12-19T08:13:55.922870+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A batch refactoring command normalized hardcoded $HOME/data/okf path references to ~/data/okf across all Python scripts in ~/.hermes/scripts, consolidated the observation-count-report BASE path to use os.path.expanduser, and aligned two shell scripts (hermes-okf-mirror.sh and nightly_okf_index.sh) to the new directory structure. All syntax checks passed, confirming the edits are valid Python and shell.

## Facts
- Command ran for 1310 ms, exit code 0, is_error false
- Replaced '$HOME/data/okf' with '~/data/okf' in all *.py files under /home/davec/.hermes/scripts/
- Fixed 10 Python files: grok_to_okf.py, hermes_conversation_export.py, grok_tag.py, claude_to_okf.py, okf_to_agentmemory.py, observation-count-report.py, abacus_to_okf.py, chatgpt_to_okf.py, consolidate_conversations.py, kilocode_conversation_export.py
- Updated observation-count-report.py BASE to os.path.expanduser('~/data/agentmemory/state_store.db')
- Updated hermes-okf-mirror.sh LOG_DIR from $HOME/data/okf/hermes-okf to $HOME/data/okf/hermes
- Updated nightly_okf_index.sh from $HOME/data/consolidated-okf to $HOME/data/okf
- os.path.expanduser('~/data/okf/bundle') resolved to /home/davec/data/okf/bundle
- Syntax checks passed: PY_OK and SH_OK

## Concepts
- path normalization / path refactoring
- Python script batch editing
- shell script maintenance
- OKF to agentmemory migration

## Files
- `/home/davec/.hermes/scripts/grok_to_okf.py`
- `/home/davec/.hermes/scripts/hermes_conversation_export.py`
- `/home/davec/.hermes/scripts/grok_tag.py`
- `/home/davec/.hermes/scripts/claude_to_okf.py`
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/home/davec/.hermes/scripts/observation-count-report.py`
- `/home/davec/.hermes/scripts/abacus_to_okf.py`
- `/home/davec/.hermes/scripts/chatgpt_to_okf.py`
- `/home/davec/.hermes/scripts/consolidate_conversations.py`
- `/home/davec/.hermes/scripts/kilocode_conversation_export.py`
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
