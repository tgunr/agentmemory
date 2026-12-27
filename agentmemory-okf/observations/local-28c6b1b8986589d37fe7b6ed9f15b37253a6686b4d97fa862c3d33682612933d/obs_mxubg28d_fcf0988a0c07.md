---
type: WebFetch
title: Read PopClip extension action requirements docs
description: browser_exec fetched https://www.popclip.app/dev/actions and extracted the requirements and action property schema
resource: agentmemory://observation/obs_mxubg28d_fcf0988a0c07
tags: ["PopClip extension API", "action requirements", "ICU regex", "app dictionary", "browser automation", "webfetch"]
timestamp: 2026-12-19T11:10:37.645847+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

A browser was used to pull PopClip's developer documentation for extension actions, focusing on the requirements field and surrounding action property schema. The captured details define how actions are conditionally shown based on text/URL/email/path requirements and regex matching, which is useful for implementing or extending PopClip actions. The output was truncated, so later property details were not captured.

## Facts
- browser_exec navigated to https://www.popclip.app/dev/actions, waited for load, and printed document body text around the "requirements" section (817 ms, success, no error)
- requirements is an array of zero or more strings such as text, url, isurl, email, and path; all listed requirements must be satisfied for the action to appear; default is [text] when omitted; an empty array [] means no requirements
- url, isurl, email, and path requirements have side effects and narrow the current text; the regex property is then applied to that possibly narrowed text using the ICU regex engine
- if the regex matches, the matched substring is passed to the action; otherwise the action is hidden
- action properties can be placed in an action dictionary, in an actions array, or at the top level; top-level properties apply to all actions unless overridden in an individual action
- common action properties include title (localizable), icon, identifier (passed to shell/AppleScript actions), excludedApps (bundle IDs), requiredApps (bundle IDs, does not check app presence), before and after strings, app dictionary, and stayVisible
- the returned page output was truncated after the start of the common properties table

## Concepts
- PopClip extension API
- action requirements
- ICU regex
- app dictionary
- browser automation

_Importance: 4 · Confidence: 1_
