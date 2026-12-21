---
type: CommandRun
title: FreePBX GraphQL mutation signatures inspected
description: Introspected addExtension, addInboundRoute, and updateExtension via the fpbx GraphQL client
resource: agentmemory://observation/obs_mvztnpew_7192b0a6a815
tags: ["GraphQL schema introspection", "FreePBX", "GraphQL mutations", "input object arguments", "fpbx Python client", "commandrun"]
timestamp: 2026-11-02T22:19:53.572205+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the FreePBX GraphQL schema to determine the argument signatures of three mutations. All three mutations accept a single input argument, so their parameters are likely passed inside an input object. This helps construct valid mutation requests.

## Facts
- The command ran in /tmp/voipboot using Python3 and imported gql from the fpbx module.
- A GraphQL schema introspection query requested the Mutation type fields including deprecated fields.
- addInboundRoute has exactly one argument named input.
- addExtension has exactly one argument named input.
- updateExtension has exactly one argument named input.
- The command exited with code 0 and printed no schema errors.

## Concepts
- GraphQL schema introspection
- FreePBX
- GraphQL mutations
- input object arguments
- fpbx Python client

_Importance: 4 · Confidence: 1_
