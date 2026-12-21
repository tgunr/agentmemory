---
type: file_edit
title: Patched git-workflows skill with repo cleanup guidance
description: Added "Cleaning up a neglected repo" section to the git-workflows skill
resource: agentmemory://observation/obs_mw9pvn46_c957fe7ae31c
tags: ["git-workflows skill", "git repository cleanup", "rename detection (-M)", "git add -A staging", ".gitignore patterns", "git status --porcelain", "git log --follow history preservation", "clone-based build verification", "file_edit"]
timestamp: 2026-11-09T20:31:47.139325+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 6
confidence: 1
---
# Summary

The agent patched the git-workflows skill to add a substantial section on cleaning up neglected repositories, covering build/git state triage, staging directory moves as renames, needed .gitignore entries, clone-based self-sufficiency verification, and scope limits before destructive cleanup. This codifies a repeatable workflow so future open-ended "fix this repo" tasks avoid hunting nonexistent bugs and avoid destroying user data.

## Facts
- Applied a patch operation to the skill named "git-workflows"; 1 operation applied successfully.
- New section inserted before "## References" is titled "Cleaning up a neglected repo".
- Guidance: determine which defect to fix before staging — check build state first (most decisive oracle, one command), then git state via `git status --porcelain | wc -l` and per-top-level-dir tally with awk/sed/sort/uniq.
- Unstaged directory move: sources appear as ` D <old path>` plus `?? <new dir>/`; stage both sides in one call with `git add -A <old paths...> <new dir>` and verify renames with `git diff --cached --stat -M`; expect `R` lines so `git log --follow` stays intact (D+A pair means similarity < 50% and history is severed).
- Moved projects leave path-coupled config (hardcoded output paths/product names) behind; grep for them and re-run the build from the new location.
- Recommended .gitignore patterns: `* [0-9].*` for cloud-sync/Finder copy duplicates, `*.xmp` and `*.imgtagplus.json` metadata sidecars, `*_digest.json` generated artifacts, `DerivedData/`, `*.dSYM/`, nested git repos, symlinks to network volumes.
- Verify a committed tree is self-sufficient by cloning to a disposable dir (`/tmp/verify`), building/testing from the clone, then deleting the clone.
- Scope-before-destroy rule: ask which boundary applies (ignore-and-commit, delete junk, local-only cleanup, explain-only); default to leaving untracked user files on disk, and report—but do not reset or bump—submodules ahead of their pointers.
- Section ends by keeping the reference `references/merge-conflict-resolution.md` under "## References".

## Concepts
- git-workflows skill
- git repository cleanup
- rename detection (-M)
- git add -A staging
- .gitignore patterns
- git status --porcelain
- git log --follow history preservation
- clone-based build verification
- git submodules
- skill patching

## Files
- `references/merge-conflict-resolution.md`

_Importance: 6 · Confidence: 1_
