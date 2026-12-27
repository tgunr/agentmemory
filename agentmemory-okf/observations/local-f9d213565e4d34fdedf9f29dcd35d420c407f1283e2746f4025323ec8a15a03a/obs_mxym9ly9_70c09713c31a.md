---
type: CommandRun
title: Explored Hermes skills directory and desktop components for secrets/vault references
description: Ran terminal commands via hermes_tools to inspect ~/.hermes/skills and ~/.hermes/hermes-agent/apps/desktop/src/components
resource: agentmemory://observation/obs_mxym9ly9_70c09713c31a
tags: ["hermes-secrets", "vault", "API key testing", "skills directory", "desktop components", "commandrun"]
timestamp: 2026-12-22T11:24:37.089505+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

A Python script ran four terminal commands through hermes_tools.terminal to inventory the Hermes skills directory and desktop agent components, specifically hunting for hermes-secrets references and vault-related files. The search revealed an archived hermes-secrets skill, an api-key-testing skill, and several vault test files under prompt-overlays, indicating active credential/vault handling surface area in the desktop app.

## Facts
- Execution duration: 7076 ms, status ok, no error
- Skills directory at /home/davec/.hermes/skills contains skills including api-key-testing, integrations/api-access, .archive/hermes-secrets
- Files matching 'hermes-secrets': /home/davec/.hermes/skills/api-key-testing/SKILL.md, .curator_ledger.jsonl, integrations/api-access/SKILL.md, .archive/hermes-secrets/SKILL.md, .usage.json
- Desktop components directory listed; includes prompt-overlays.vault-code.test.tsx, prompt-overlays.vault-save-login.test.tsx, prompt-overlays.vault-unlock.test.tsx
- No files matched 'API key|env var' grep in settings components
- User home is /home/davec

## Concepts
- hermes-secrets
- vault
- API key testing
- skills directory
- desktop components

## Files
- `/home/davec/.hermes/skills`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/components`
- `/home/davec/.hermes/skills/api-key-testing/SKILL.md`
- `/home/davec/.hermes/skills/integrations/api-access/SKILL.md`
- `/home/davec/.hermes/skills/.archive/hermes-secrets/SKILL.md`

_Importance: 5 · Confidence: 1_
