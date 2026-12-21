---
type: FileRead
title: Loaded skill-library-maintenance skill definition
description: Meta-skill for curating class-level skills and refusing edits to protected ones
resource: agentmemory://observation/obs_mu6ynlp7_58ef7c6ad4ae
tags: ["skill-library-maintenance", "skill curation", "class-level skills", "umbrella skill", "protected skills", "meta-task", "user preference embedding", "skill library maintenance", "fileread"]
timestamp: 2026-09-18T12:54:45.401226+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 6
confidence: 1
---
# Summary

The agent loaded the skill-library-maintenance skill definition, which governs meta-tasks of curating the skill library after sessions. It establishes a preference-ordered decision procedure (update loaded skill → update existing umbrella → add references/templates/scripts support files → create new class-level umbrella), mandates class-level naming over session-specific artifacts, and enumerates protected skill categories that writes are refused for. This is important reference material for any subsequent skill/memory curation work in the session.

## Facts
- Skill name: skill-library-maintenance; description: "Curate class-level skills; never edit protected ones."; category: rare
- Trigger: a review/scheduled pass to update the skill library after a conversation (e.g. "review the conversation above and update the skill library", self-improvement review, end-of-session curation); also proactively after a user correction, new technique, or workflow fix.
- META task: deliverable is skill/memory changes, not user-facing work; only memory and skill-management tools are available (other tool calls denied at runtime).
- Core principle: class-level skills with rich SKILL.md plus `references/` directory for session-specific detail; avoid flat lists of narrow one-session skills like `fix-x-today` or `debug-y-2026-08-12`.
- Decision procedure (preference order): 1) update a currently-loaded curator-managed skill; 2) update an existing umbrella via `skills_list` + `skill_view` (add subsection, pitfall, or broaden trigger); 3) add a support file under an existing umbrella — `references/<topic>.md` for session detail and knowledge banks, `templates/<name>.<ext>` for starter files, `scripts/<name>.<ext>` for re-runnable actions, each with a one-line pointer in SKILL.md; 4) create a new class-level umbrella skill only when no existing skill covers the class, named class-level (never a PR number, error string, feature codename, or fix-X/debug-Y/audit-Z-today artifact).
- Signals warranting action: user corrected style/tone/format/verbosity (e.g. "stop doing X", "too verbose", "don't format like this", "just give me the answer", "remember this") is a first-class skill signal, not merely memory; user corrected workflow/approach/sequence; a non-trivial technique, fix, workaround, debugging path, or tool-usage pattern emerged; a loaded skill turned out wrong, missing a step, or outdated → patch it now.
- User-preference embedding: style/format/workflow preferences belong in the SKILL.md body, not only memory — memory holds "who the user is and current state of operations"; skills hold "how to do this class of task for this user".
- Protected skills that must NOT be edited (writes refused): bundled skills shipped with Hermes (e.g. `hermes-agent`); hub-installed skills (`hermes skills install`) identified by `metadata.source.repository` pointing to a 3rd-party GitHub/remote repo (visible in `skill_view` output); skills in `skills.external_dirs` (externally owned); PINNED skills (`hermes curator pin`, only the user in a foreground session can change them); user-owned skills (content truncated at this point).

## Concepts
- skill-library-maintenance
- skill curation
- class-level skills
- umbrella skill
- protected skills
- meta-task
- user preference embedding
- skill library maintenance

## Files
- `SKILL.md`

_Importance: 6 · Confidence: 1_
