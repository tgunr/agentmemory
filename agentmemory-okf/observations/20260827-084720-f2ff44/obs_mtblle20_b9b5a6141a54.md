---
type: subagent
title: Skill 'hermes-gateway-platforms' created
description: Configuration skill for removing/disabling Hermes gateway platforms
resource: agentmemory://observation/obs_mtblle20_b9b5a6141a54
tags: ["Hermes gateway platform removal", ".env vs config.yaml precedence", "launchctl kickstart gateway restart", "Hermes skill authoring conventions", "subagent"]
timestamp: 2026-08-27T14:08:15.717970+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

A configuration skill named hermes-gateway-platforms was created to document complete removal/disablement of Hermes gateway platforms such as BlueBubbles. The skill emphasizes that setting enabled: false in config.yaml does not stop a platform if its credentials remain in .env, because adapters prefer .env over the config flag and spawn reconnection watchers. The creation succeeded but emitted lint warnings for missing metadata fields (version, author, license, metadata.hermes.tags, metadata.hermes.related_skills) and a dangling reference to a nonexistent references/bluebubbles-case.md file.

## Facts
- Skill name: hermes-gateway-platforms, category: configuration
- Skill path: configuration/hermes-gateway-platforms; SKILL.md at /Users/davec/.hermes/skills/configuration/hermes-gateway-platforms/SKILL.md
- Creation succeeded; creation message, path, and skill_md returned in output
- Lint warnings: missing frontmatter version, author, license, and metadata.hermes.tags/related_skills
- Dangling reference: body references references/bluebubbles-case.md which does not exist
- Key gotcha: config enabled: false is insufficient; adapters prefer .env credentials and spawn persistent reconnection watchers
- Removal steps: strip PLATFORM_* env vars from all .env files via strip_platform_env.py, remove config block via hermes_cli config unset, delete pending messages, restart gateway via launchctl kickstart

## Concepts
- Hermes gateway platform removal
- .env vs config.yaml precedence
- launchctl kickstart gateway restart
- Hermes skill authoring conventions

## Files
- `/Users/davec/.hermes/skills/configuration/hermes-gateway-platforms/SKILL.md`

_Importance: 5 · Confidence: 1_
