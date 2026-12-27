---
type: CommandRun
title: skill_manage patch rejected: skill not curator-managed
description: Attempted to patch references/internal-error.md with command.dispatch bug fixes
resource: agentmemory://observation/obs_mto6qjvu_aa38a8f6cc52
tags: ["skill_manage curator patch", "user-owned skills off-limits to autonomous curation", "hermes curator adopt", "command.dispatch handler bugs", "methods_tools.py", "commandrun"]
timestamp: 2026-09-05T09:33:22.597450+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

An autonomous curator attempted to patch references/internal-error.md to document four confirmed bugs in the hermes-slash-command-dispatch skill's command.dispatch handler, including fixes for methods_tools.py. The operation was rejected because the skill autonomous-ai-agents/classify is user-owned and not curator-managed, with no usage record. The patch must be applied manually or the skill must first be adopted via `hermes curator adopt autonomous-ai-agents/classify`.

## Facts
- Tool: skill_manage with action "patch" on file references/internal-error.md
- Skill name in patch: hermes-slash-command-dispatch
- Error: "Refusing background curator patch for skill 'autonomous-ai-agents/classify': the skill is not curator-managed (no usage record). User-owned skills are off-limits to autonomous curation."
- Suggested remediation: Run `hermes curator adopt autonomous-ai-agents/classify` to opt the skill in
- Patch content documented four bugs (A-D) in command.dispatch handler: NameError on _substitute_quick_command_args, subprocess.TimeoutExpired, ValueError from shlex.split with unbalanced quotes, and substitution helper never called from _dispatch_quick
- Fixes targeted methods_tools.py: explicit import, timeout raised to 120s with try/except returning errors 4019/4020, shlex.split ValueError fallback, and calling _substitute_quick_command_args in _dispatch_quick with if arg: guard

## Concepts
- skill_manage curator patch
- user-owned skills off-limits to autonomous curation
- hermes curator adopt
- command.dispatch handler bugs
- methods_tools.py

## Files
- `references/internal-error.md`
- `methods_tools.py`

_Importance: 5 · Confidence: 1_
