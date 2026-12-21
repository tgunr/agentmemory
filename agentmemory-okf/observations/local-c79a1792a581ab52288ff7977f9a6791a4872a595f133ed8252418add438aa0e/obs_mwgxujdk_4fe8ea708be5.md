---
type: discovery
title: Unresolved merge conflict marker in project-menu test
description: Merge conflict marker found in test file at /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mwgxujdk_4fe8ea708be5
tags: ["git merge conflict", "merge conflict marker", "React testing library", "discovery"]
timestamp: 2026-11-14T21:49:15.798108+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

A terminal command displaying lines 203-211 of the project-menu test file revealed an unresolved git merge conflict marker. The marker references a commit about archiving Projects from the sidebar and switching them from the statusbar. This unresolved conflict could break test execution or the build and needs to be resolved.

## Facts
- Git merge conflict marker `>>>>>>> 05254116f` found in apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx at line 208
- Conflicting commit message: feat(desktop): archive Projects from the sidebar and switch them from the statusbar
- Affected test case: does not offer Archive on an auto project
- Repository working directory: /Users/davec/.hermes/hermes-agent

## Concepts
- git merge conflict
- merge conflict marker
- React testing library

## Files
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`

_Importance: 5 · Confidence: 1_
