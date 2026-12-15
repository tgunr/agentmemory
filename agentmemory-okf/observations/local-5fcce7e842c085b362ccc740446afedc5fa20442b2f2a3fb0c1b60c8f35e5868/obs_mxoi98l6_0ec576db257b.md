---
type: CommandRun
title: Inspect LaunchControl Helper configuration
description: Analyzing XPC services and LaunchDaemons for LaunchControl
resource: agentmemory://observation/obs_mxoi98l6_0ec576db257b
tags: ["XPC services", "Mach services", "LaunchDaemons", "ServiceManagement", "PrivilegedHelperTools", "commandrun"]
timestamp: 2026-12-15T09:34:39.546582+00:00
source: agentmemory
session_id: local-5fcce7e842c085b362ccc740446afedc5fa20442b2f2a3fb0c1b60c8f35e5868
importance: 5
confidence: 1
---
# Summary

The command inspected the LaunchControl application bundle and system service status. It confirmed the presence of the LaunchControl helper service and its XPC/Mach service configuration, though the service is currently in a 'not running' state.

## Facts
- Helper service identifier: com.soma-zone.LaunchControl.Helper
- MachServices defined: com.soma-zone.LaunchControl.Helper
- Service state: not running (submitted by smd.110)
- Team Identifier: H665B6EEXC
- Parent bundle: com.soma-zone.LaunchControl (version 2757)
- The helper is managed via com.apple.xpc.ServiceManagement

## Concepts
- XPC services
- Mach services
- LaunchDaemons
- ServiceManagement
- PrivilegedHelperTools

## Files
- `/Applications/LaunchControl.app/Contents/Info.plist`
- `/Applications/LaunchControl.app/Contents/Library/LaunchDaemons/LaunchControlHelper-Launchd.plist`

_Importance: 5 · Confidence: 1_
