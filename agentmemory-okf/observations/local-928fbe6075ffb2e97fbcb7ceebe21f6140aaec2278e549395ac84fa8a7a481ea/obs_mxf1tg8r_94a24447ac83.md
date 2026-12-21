---
type: Search
title: Search for "vault" in ~/.hermes returned 199 matches
description: Found browser-authentication skill docs describing vault-based credential filling
resource: agentmemory://observation/obs_mxf1tg8r_94a24447ac83
tags: ["browser vault", "credential injection", "browser-authentication skill", "SSO login flow", "SPA form input events", "agent-driven sign-in", "search_files", "search"]
timestamp: 2026-12-08T18:44:33.531178+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 4
confidence: 1
---
# Summary

A grep for "vault" across the ~/.hermes config/skills tree found 199 matches, with the first grouped result being the browser-authentication SKILL.md. That skill documents the sanctioned agent-driven sign-in flow: origin-bound vault handles, server-side password injection, SPA-safe input events, active-tab verification, and a user-typed fallback. The search was truncated at 20 matches, so follow-up searches with offset or narrower file_glob are needed to locate the other vault-related references.

## Facts
- search_files pattern "vault" under /Users/davec/.hermes with context=3, limit=20 returned total_count 199 (truncated; results are a lower bound; hint suggests offset=20 or narrower pattern/file_glob)
- Top hit: /Users/davec/.hermes/skills/web/browser-authentication/SKILL.md, skill name "browser-authentication", description "Sign-in and login recovery: vault, SSO, reset mail."
- Sign-in procedure: open sign-in page with new_tab, enumerate inputs (type/name/visibility) before filling; if field missing, dump visible text and button labels rather than guessing selectors.
- Check vault first via browser_vault_list on the login page; vault items appear as origin-bound handles with metadata only.
- Identifier is typed manually via fill_input, then browser_vault_fill with the handle — passwords are injected server-side and never pass through chat.
- React/SPA forms require native value setter plus input/change events; plain value assignment doesn't bind framework state and Continue button silently no-ops.
- Verify the ACTIVE tab is still the target site before every vault call and click, since SSO flows and auth popups steal focus mid-flow.
- At password step, trigger browser_vault_save_login (label = site name) to save login origin-bound; if no prompt after refocusing, retry once then move on, don't loop.
- Fallback when no vault item or vault flow errors: have the USER type the password directly into the visible browser window and click through themselves; never ask for it in chat or type via fill_input.
- Confirm login state from page text (sign-in buttons gone, avatar/member markers present) before declaring success or re-fetching gated content.
- Skill links to references/account-recovery-probes.md for read-only probes (account state from config token, SSO endpoint liveness, reset A/B folder sweep, Chrome saved credentials) and has a "Vault backend triage" section.
- Hook duration 3703 ms, status ok, no error; task_id local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea, tool_call_id call_040a1965c0ddf80b5d18ed85.

## Concepts
- browser vault
- credential injection
- browser-authentication skill
- SSO login flow
- SPA form input events
- agent-driven sign-in
- search_files

## Files
- `/Users/davec/.hermes/skills/web/browser-authentication/SKILL.md`
- `/Users/davec/.hermes/skills/web/browser-authentication/references/account-recovery-probes.md`

_Importance: 4 · Confidence: 1_
