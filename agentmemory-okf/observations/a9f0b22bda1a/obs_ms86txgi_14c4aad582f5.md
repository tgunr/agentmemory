---
type: Error
title: Skill patch failed: 'productivity/projects' not found in profile 'ai'
description: Attempted to update sqlite query snippet to use profile-scoped projects.db path
resource: agentmemory://observation/obs_ms86txgi_14c4aad582f5
tags: ["skill_manage patch", "profile-scoped sqlite database", "HERMES_PROFILE", "sqlite3 JOIN query", "profile 配置文件", "error"]
timestamp: 2026-07-31T00:11:59.004502+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 4
confidence: 1
---
# Summary

A patch to the productivity/projects skill was rejected because that skill does not exist in the active profile 'ai'. The attempted edit would have made the project-folder lookup query profile-aware by deriving the sqlite DB path from ${HERMES_PROFILE:-default}. The change is still pending and requires locating the skill's correct name or profile via skills_list().

## Facts
- Action: skill_manage patch on skill name "productivity/projects"
- Error returned: "Skill 'productivity/projects' not found in active profile 'ai'. Use skills_list() to see available skills."
- Intended change: replace hardcoded path ~/.hermes/projects.db with PROJDB=~/.hermes/profiles/${HERMES_PROFILE:-default}/projects.db
- Intended query joins projects p with project_folders pf on p.id=pf.project_id, selecting p.name, pf.path, pf.label, pf.is_primary, filtered by p.slug='<slug>'
- Active profile is 'ai'; skill may live under a different profile or need skills_list() discovery

## Concepts
- skill_manage patch
- profile-scoped sqlite database
- HERMES_PROFILE
- sqlite3 JOIN query
- profile 配置文件

## Files
- `~/.hermes/profiles/${HERMES_PROFILE:-default}/projects.db`
- `~/.hermes/projects.db`

_Importance: 4 · Confidence: 1_
