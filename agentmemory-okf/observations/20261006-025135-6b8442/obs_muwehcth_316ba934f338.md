---
type: file_write
title: Created project-context verification and repository audit scripts
description: skill_manage applied two Python helper writes under scripts/
resource: agentmemory://observation/obs_muwehcth_316ba934f338
tags: ["Hermes prompt builder", "context injection verification", "AGENTS.md skeleton generation", "repository audit", "Python standard library scripts", "file_write"]
timestamp: 2026-10-06T08:12:02.210525+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 6
confidence: 1
---
# Summary

The skill_manage call created two scripts for project-context automation: one empirically verifies that a project context file injects for a given cwd, and one audits a repo to draft an AGENTS.md skeleton. Both writes succeeded, making the helpers available as project-context tooling.

## Facts
- skill_manage returned success true with operations_applied 2 for writes to scripts/verify_injection.py and scripts/audit_repo.py.
- verify_injection.py is run as python3 verify_injection.py cwd [needle] and exits 0 only when a project context file is loaded; with a needle, only when that string is present in injected text.
- The script re-execs into the Hermes venv when agent.prompt_builder cannot be imported, because prompt building requires ruamel.yaml, and otherwise uses the current Python interpreter.
- Its probe inserts the Hermes agent tree into sys.path and calls build_context_files_prompt with cwd and skip_soul=True, then prints character count and whether the needle is present.
- Hermes home defaults to HERMES_HOME or ~/.hermes, and the script looks for the agent tree plus venv interpreters at .venv/bin/python3 or venv/bin/python3.
- audit_repo.py is stdlib-only and prints a draft AGENTS.md skeleton after auditing a repository; usage is python3 audit_repo.py path.
- The audit skips common generated directories such as .git, .venv, node_modules, __pycache__, dist, build, .next, and target, and counts rather than lists noise files matching suffixes like .log, .pyc, images, PDFs, archives, and .lock.
- It also defines noise names including .DS_Store, package-lock.json, poetry.lock, and uv.lock, and uses a documented filenames set for known docs such as SPEC.md, README.md, CONTRIBUTING.md, CHANGELOG.md, and ARCHITECTURE.md.

## Concepts
- Hermes prompt builder
- context injection verification
- AGENTS.md skeleton generation
- repository audit
- Python standard library scripts

## Files
- `scripts/verify_injection.py`
- `scripts/audit_repo.py`

_Importance: 6 · Confidence: 1_
