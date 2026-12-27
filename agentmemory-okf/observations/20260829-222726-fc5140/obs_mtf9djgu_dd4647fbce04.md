---
type: Error
title: Curator refused patch to non-curator-managed skill 'optimize'
description: skill_manage patch rejected — user-owned skills are off-limits to autonomous curation
resource: agentmemory://observation/obs_mtf9djgu_dd4647fbce04
tags: ["Autonomous curation", "Skill management", "Curator-managed skills", "User-owned skills", "created_by=None", "error"]
timestamp: 2026-08-30T03:37:18.795459+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

An autonomous curator attempted to patch the 'optimize' skill's documentation with expanded --apply safety guardrails, but the skill_manage tool rejected it because the skill is user-owned (created_by=None) and not curator-managed. The system refuses autonomous modifications to such skills and requires explicit adoption via `hermes curator adopt optimize` before curation is permitted. The rejected content emphasized that --apply re-runs the classifier fresh with no cached suggestion, requires HERMES_HOME pointed at the active profile, and blocks writes when confidence is below 0.80 or the server set is empty to prevent silently disabling always-on MCP servers.

## Facts
- Tool skill_manage action=patch targeted skill name 'optimize' with updated --apply guardrail documentation.
- Error: Refusing background curator patch — skill is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation.
- Suggested remediation: run `hermes curator adopt optimize` to opt the skill into curator management.
- The rejected patch documented hard --apply guardrails: exact original prompt required, force active profile via HERMES_HOME, never apply empty/zero-confidence sets (threshold < 0.80), and use `--enable` to pin a known-good set.
- MCP enabled flags are written via apply_classify.py to $HERMES_HOME/config.yaml; active profile is ~/.hermes/profiles/default/config.yaml, not root ~/.hermes/config.yaml.
- Classifier is nondeterministic; same prompt can return different server sets across sessions.
- Referenced script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py; guardrail doc: references/apply-guardrails.md.

## Concepts
- Autonomous curation
- Skill management
- Curator-managed skills
- User-owned skills
- created_by=None

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/config.yaml`
- `references/apply-guardrails.md`

_Importance: 5 · Confidence: 1_
