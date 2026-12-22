---
type: CommandRun
title: Surveyed projects.py copies across Hermes profiles and inspected verify harness
description: Ran terminal command to list duplicate project scripts and grep verify_projects.py structure
resource: agentmemory://observation/obs_mtd89gi0_2a9116d38bd8
tags: ["Hermes profiles", "duplicated project scripts", "verify harness", "tempfile sandboxing", "HERMES_PROJECT_FILE environment injection", "commandrun"]
timestamp: 2026-08-28T17:30:36.358848+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

A terminal command listed duplicated copies of projects.py across nine Hermes profiles and grepped the verify_projects.py harness for its structure. The output confirms the script is replicated across profiles and reveals that the verify harness instantiates scripts in isolated temp directories via tempfile.mkdtemp and injects HERMES_PROJECT_FILE into the environment, indicating a sandboxed testing pattern for project scripts.

## Facts
- Nine profile copies of projects.py exist under /Users/davec/.hermes/profiles/{ai,cc,default,develop,ollama,personal,ranch,shop,systems}/skills/productivity/projects/scripts/projects.py
- verify_projects.py is located at /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/verify_projects.py
- verify_projects.py imports tempfile (line 24), uses tempfile.mkdtemp(prefix="hermes-verify-projects-") in fresh() (line 57), and sets env["HERMES_PROJECT_FILE"] (line 62)
- Key functions in verify_projects.py: discover_scripts() (line 35), check() (line 49), fresh() (line 56), run() (line 68), pm() (line 75), scenarios() (line 79), main() (line 141)
- Command completed successfully with exit code 0

## Concepts
- Hermes profiles
- duplicated project scripts
- verify harness
- tempfile sandboxing
- HERMES_PROJECT_FILE environment injection

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/verify_projects.py`
- `/Users/davec/.hermes/profiles/ai/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/default/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/develop/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/ollama/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/personal/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/ranch/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/shop/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/systems/skills/productivity/projects/scripts/projects.py`

_Importance: 4 · Confidence: 1_
