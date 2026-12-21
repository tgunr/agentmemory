---
type: Search
title: Search profile selection and switch APIs in desktop profiles
description: Search in apps/desktop/src/app/profiles for selectProfile|switchTo
resource: agentmemory://observation/obs_muqjxcqs_a521603eb4ab
tags: ["profile selection", "profile switching", "active profile management", "Vitest mocking", "React component testing", "profile deletion flow", "search"]
timestamp: 2026-10-02T05:57:49.627138+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 2
confidence: 1
---
# Summary

A search for profile switching and selection symbols in the desktop profiles directory found 47 matches, but the first 30 were truncated. The visible results focus on index.test.tsx expectations around profile selection, active-profile behavior, and deletion ordering.

## Facts
- Search path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/profiles; pattern: selectProfile|switchTo; context: 3; limit: 30.
- Reported total_count: 47, with truncated results and total_count_is_lower_bound true; only the first 30 matches were shown.
- Matches are path-grouped; the visible file is index.test.tsx under the profiles directory.
- index.test.tsx imports deleteProfile, getProfileSoul, and updateProfileSoul from '@/hermes'; retireLocalProfileGateways from '@/store/gateway'; refreshProfiles, selectProfile, and setActiveProfile from '@/store/profile'; type ProfileInfo from '@/types/hermes'; and ProfilesView from './index'.
- Mocks are vi.fn for refreshProfiles (async returning [] as ProfileInfo[]), selectProfile, and setActiveProfile; profileLabel trims display_name or falls back to name.
- Tests expect retireLocalProfileGateways to run before deleteProfile, selectProfile called with 'default', and setActiveProfile called with 'default' when deleting the default profile.
- A separate test deletes a non-active named profile: it expects deleteProfile called with NAMED_PROFILE, selectProfile not called, and the Delete dialog button gone after deletion settles, confirming the active profile is not re-homed.
- Visible test code includes imports around lines 4-9, mocks around lines 69-74, and deletion assertions around lines 190-209.

## Concepts
- profile selection
- profile switching
- active profile management
- Vitest mocking
- React component testing
- profile deletion flow

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/profiles/index.test.tsx`

_Importance: 2 · Confidence: 1_
