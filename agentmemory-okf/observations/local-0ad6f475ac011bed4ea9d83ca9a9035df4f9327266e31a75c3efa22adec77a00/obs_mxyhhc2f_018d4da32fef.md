---
type: CommandRun
title: Searched desktop.md for project-related Hermes Desktop docs
description: Grep of user-guide desktop.md found project/worktree/cwd documentation
resource: agentmemory://observation/obs_mxyhhc2f_018d4da32fef
tags: ["Hermes Desktop", "projects sidebar", "Git repository discovery", "Git worktrees", "local HTML preview sandboxing", "config.yaml", "HERMES_DESKTOP_CWD", "commandrun"]
timestamp: 2026-12-22T09:10:39.447474+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

A terminal grep in the Hermes docs found detailed project management behavior in desktop.md. The results cover sidebar and project organization, Git repository discovery, local HTML preview restrictions, project ordering, cwd configuration, and Git worktrees.

## Facts
- Hermes Desktop is chat-first with a left sidebar; supports multiple simultaneous agent conversations, messaging providers, artifacts, browsing project folder structures, and multiple projects at once (desktop.md line 268).
- Local HTML previews are sandboxed to their folder and subfolders; files elsewhere and credential files such as .env or SSH keys, even inside that folder, are refused; pages from home/temp/filesystem/drive roots or Hermes/profile homes load only themselves; local pages cannot start web workers (line 291).
- Hermes Desktop discovers local Git repositories for the Projects sidebar by scanning the home directory to a bounded depth; per-agent config.yaml can disable this with repo_scan_enabled: false, clearing disk-discovery cache rows while preserving explicit projects and repositories inferred from intentional Hermes sessions (lines 323, 332).
- Group by → Projects previews each project's three most recent sessions, shows a Show all N sessions row, and provides a sidebar Show all sessions toggle that removes the preview cap for every project; project order is saved per agent via drag or Move up/Move down (lines 338, 340).
- The working directory can be explored and previewed in-app; set the initial project directory with hermes desktop --cwd <path> or HERMES_DESKTOP_CWD; the CLI table says --cwd PATH is the initial project directory for desktop chat sessions (lines 364, 714).
- Worktrees: Cmd/Ctrl+Shift+B or New worktree creates a Git worktree on a new branch for parallel agent work; worktrees appear as lanes under the project; removal can delete the worktree directory with the branch staying or hide the lane leaving it on disk, with a force option for uncommitted changes; a chat follows the agent to the worktree lane at the end of the turn when asked to make/work in it, while deliberately switched workspaces stay put (line 435).

## Concepts
- Hermes Desktop
- projects sidebar
- Git repository discovery
- Git worktrees
- local HTML preview sandboxing
- config.yaml
- HERMES_DESKTOP_CWD

## Files
- `/Users/davec/.hermes/hermes-agent/apps/docs/content/en/user-guide/desktop.md`

_Importance: 4 · Confidence: 1_
