---
layout: post
title: "Iterating on the Agentic Platform, Part 3: Production Grade"
date: 2026-12-30 00:00:00
description: full GitOps, a methodical promotion path across environments, RBAC everywhere, and identity for agents
tags: agentic-platform-series platform-engineering ai agents mcp gitops rbac identity
categories: technology
published: false
mermaid:
  enabled: true
  zoomable: true
---

<!-- TODO on publish: in Parts 1 and 2, link Part 3 with post_url (series boxes and any mentions of Part 3); in this post, link back to Parts 1 and 2 where relevant. -->

<!-- prettier-ignore -->
> **Iterating on the Agentic Platform**, a 3-part series
>
> 1. [Bootstrapping]({% post_url 2026-12-30-iterating-on-the-agentic-platform-part-1-bootstrapping %})
> 2. [Building for Scale]({% post_url 2026-12-30-iterating-on-the-agentic-platform-part-2-building-for-scale %})
> 3. **Production Grade** (this post)
{: .block-tip }

## Recap: where Part 2 left us

- A scalable platform, now carrying production expectations

## Full GitOps

- Git as the single source of truth for every environment
- What is reconciled and by what
- Drift detection and rollbacks

## A methodical promotion path

- From Part 1's branch-based dev / prod split to GitOps-driven promotion
- Environments and what each one is for
  - Shared Terragrunt sandbox (platform engineers only, for critical breaking changes); dev for regular or intrusive changes
  - Ephemeral environments: discussed, deprioritised; cluster bootstrap takes 20-40 min even with Terraform / Terragrunt, has a cost, and a small team was happy to share
- How a change moves between them: gates, tests, approvals
- Promoting agents and MCP servers, not just code: prompts, model versions, tool permissions

## RBAC everywhere

- Cloud IAM, Kubernetes, Git and the platform's own APIs
- Least privilege for humans and workloads
- Ownership and tenancy boundaries between teams

## AuthN/Z and identity for agents

- From shared API keys to real identities: users, services and agents
- Workload identity for agents and MCP servers
- Authorization in delegation chains: user → agent → agent → tool (builds on the open challenge in the Primitives post)
- Auditing what an agent did, and on whose behalf

## What is still open

- Policy authoring and ownership; explaining rejected calls
- Durable execution, state and memory

## Series wrap-up

- The maturity path in one view: bootstrap → scale → production grade
- What we would do the same, and what we would change
