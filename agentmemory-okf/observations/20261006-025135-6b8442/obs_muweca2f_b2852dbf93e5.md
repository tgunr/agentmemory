---
type: file_edit
title: Appended TOKEN DISCIPLINE block to worker/default SOUL.md; verification import failed
description: Root SOUL.md already had the full version; worker and default profiles now match with a one-line summary
resource: agentmemory://observation/obs_muweca2f_b2852dbf93e5
tags: ["SOUL.md persona/profile config", "token discipline / reply brevity rules", "context files prompt injection", "Hermes Agent profiles", "post-compaction instruction persistence", "kanban handoff reporting format", "ruamel.yaml dependency", "wrong Python interpreter / missing module", "file_edit"]
timestamp: 2026-10-06T08:08:05.365080+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 6
confidence: 1
---
# Summary

The agent added a condensed TOKEN DISCIPLINE directive to the worker and default profile SOUL.md files so behavior rules survive compaction and kanban handoffs; the root SOUL.md already carried an expanded version. It then attempted to confirm that AGENTS.md context injection works for the imgtagplus-fork project by calling build_context_files_prompt, but the check crashed because the system python3 lacks the ruamel package. Re-running with the Hermes project venv's interpreter is required to complete verification.

## Facts
- Appended identical block to /Users/davec/.hermes/profiles/worker/SOUL.md and /Users/davec/.hermes/profiles/default/SOUL.md via `cat >> ... <<'EOF'`.
- Block text: "TOKEN DISCIPLINE (every reply, incl. kanban handoffs and post-compaction turns): No tool narration. Batch independent reads/searches in one turn. Never re-read files already read this session (incl. pre-compaction summary). One conclusion at end only. Final report = what changed / how verified (exact command + result) / what's left."
- /Users/davec/.hermes/SOUL.md already contains a fuller 6-bullet version (item 3) covering the same rules plus "Prefer `grep -n` + ranged reads over full-file reads."
- Both profile SOUL.md files begin with "You are Hermes Agent, built by Nous Research..." persona text, then the new TOKEN DISCIPLINE line.
- Verification script: `python3 -c` importing `agent.prompt_builder.build_context_files_prompt(cwd='/Users/davec/Desktop/DXF/imgtagplus-fork', skip_soul=True)` from /Users/davec/.hermes/hermes-agent, checking char count and presence of 'converter.py'.
- Verification failed: ModuleNotFoundError: No module named 'ruamel' at hermes_yaml.py line 10 (`from ruamel.yaml import YAML`), imported transitively via agent/model_metadata.py (CHARS_PER_TOKEN) → agent/prompt_builder.py line 22.
- Tool hint: wrong interpreter likely — activate project venv or invoke its python directly before pip installing.

## Concepts
- SOUL.md persona/profile config
- token discipline / reply brevity rules
- context files prompt injection
- Hermes Agent profiles
- post-compaction instruction persistence
- kanban handoff reporting format
- ruamel.yaml dependency
- wrong Python interpreter / missing module

## Files
- `/Users/davec/.hermes/profiles/worker/SOUL.md`
- `/Users/davec/.hermes/profiles/default/SOUL.md`
- `/Users/davec/.hermes/SOUL.md`
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`
- `/Users/davec/.hermes/hermes-agent/agent/model_metadata.py`
- `/Users/davec/.hermes/hermes-agent/hermes_yaml.py`

_Importance: 6 · Confidence: 1_
