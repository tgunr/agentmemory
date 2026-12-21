---
type: CommandRun
title: Verify git stash patch applicability in hermes-agent
description: Post-tool check of stash@{0} diff and git apply --check
resource: agentmemory://observation/obs_mv2pymvp_ead45d4ab4f0
tags: ["git stash", "git apply --check", "patch verification", "React status bar", "session context", "desktop i18n", "gateway contract", "TUI gateway", "commandrun"]
timestamp: 2026-10-10T18:20:01.232984+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

The agent verified whether git stash entry stash@{0} can be reapplied by generating its patch and running a dry-run apply check. The stash contains a broad set of desktop, shared-contract, locale, and TUI gateway changes, with notable work around a unified session-context statusbar item. The visible output stopped before the apply-check result, so the verification outcome remains unconfirmed.

## Facts
- Ran in ~/.hermes/hermes-agent: git stash show -p stash@{0} --stat, then wrote the full stash diff to /tmp/hermes-verify-stash0.patch and ran git apply --check.
- Stash stat reports 11 files changed, 517 insertions(+), 23 deletions(-).
- Files touched include apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx, apps/desktop/src/i18n/en.ts, apps/desktop/src/i18n/types.ts, apps/desktop/src/store/session-context.test.ts, apps/desktop/src/store/session-context.ts, apps/shared/src/gateway-contract.generated.ts, apps/shared/src/gateway-contract.openrpc.json, hermes_cli/venv_sync.py, locales/_keys.desktop.json, tui_gateway/contracts/prompt_voice.py, and tui_gateway/methods_prompt.py.
- use-statusbar-items.tsx removes useNavigate, ConnectionSwitcher, ProfileSwitcher, $profileRailVisible, and SETTINGS_ROUTE imports; adds SessionContextRail; and replaces three compact switchers with one labeled session-context group.
- The observation output was truncated before the final APPLIES CLEAN or conflicts verdict, so clean patch applicability is not confirmed here.

## Concepts
- git stash
- git apply --check
- patch verification
- React status bar
- session context
- desktop i18n
- gateway contract
- TUI gateway

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `apps/desktop/src/store/session-context.test.ts`
- `apps/desktop/src/store/session-context.ts`
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-contract.openrpc.json`
- `hermes_cli/venv_sync.py`
- `locales/_keys.desktop.json`
- `tui_gateway/contracts/prompt_voice.py`
- `tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
