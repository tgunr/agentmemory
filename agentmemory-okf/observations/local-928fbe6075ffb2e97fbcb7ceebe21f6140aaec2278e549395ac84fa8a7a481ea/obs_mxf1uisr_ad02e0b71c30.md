---
type: discovery
title: Loaded browser-authentication skill for agent-driven sign-ins
description: Skill doc covering vault-based logins, SSO detection, and paywalled content access
resource: agentmemory://observation/obs_mxf1uisr_ad02e0b71c30
tags: ["browser authentication automation", "vault credential injection (Bitwarden)", "SSO-linked account detection", "paywall handling with web_extract", "React controlled form value setter", "agent browser automation", "discovery"]
timestamp: 2026-12-08T18:45:23.499653+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 5
confidence: 1
---
# Summary

The agent viewed the browser-authentication skill to guide browser-driven sign-ins for vault logins, SSO, and paywalled content. The document prescribes a concrete workflow: try a single direct extract, gather facts from primary sources in parallel, then authenticate via vault injection with careful form handling and tab-focus checks. It also defines a fallback where the user types credentials themselves, so the password never passes through the agent or chat.

## Facts
- Skill "browser-authentication" handles sign-in and login recovery: vault (Bitwarden/local), SSO, and reset mail via browser tools.
- For paywalled content: first try web_extract once; if only a preview returns, go straight to authentication after at most one mirror attempt (Freedium, Wayback, text proxies).
- In parallel, pull substance from primary sources (vendor blog/announcement, episode page, one critical counterweight) so the user's answer is not blocked on login.
- Sign-in procedure: open sign-in page with new_tab, enumerate inputs before filling; check browser_vault_list first, type the identifier via fill_input, then browser_vault_fill with the origin-bound handle — passwords are injected server-side and never pass through chat.
- React/SPA forms require setting value via the native value setter plus input/change events; plain value assignment does not bind framework state and the Continue button silently no-ops.
- Verify the active tab is still the target site before every vault call and click, since SSO flows and auth popups can steal focus mid-flow.
- At the password step trigger browser_vault_save_login (label = site name); if no prompt appears after refocusing, retry once then move on — do not loop.
- Fallback when no vault item or vault flow errors: have the user type the password directly into the visible browser window; never ask for it in chat or type it via fill_input.
- Confirm login state from page text (sign-in buttons gone, avatar/member markers present) before declaring success or re-fetching gated content.
- SSO-linked accounts: an email-first form rejecting the real email, especially with an Apple/Google auth tab popping up, means the account is SSO-linked — do not retry the same email; route via "see all sign in options" to the provider and ask the user their sign-in method after the first credential rejection.
- Enumerate what the page actually renders before assuming an SSO option exists.

## Concepts
- browser authentication automation
- vault credential injection (Bitwarden)
- SSO-linked account detection
- paywall handling with web_extract
- React controlled form value setter
- agent browser automation

_Importance: 5 · Confidence: 1_
