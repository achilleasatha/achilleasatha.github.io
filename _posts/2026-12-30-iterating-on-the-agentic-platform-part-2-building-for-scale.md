---
layout: post
title: "Iterating on the Agentic Platform, Part 2: Building for Scale"
date: 2026-12-30 00:00:00
description: moving from a Cloud Run bootstrap to a Kubernetes-based agentic platform with observability, registries and a model gateway
tags: agentic-platform-series platform-engineering ai agents mcp kubernetes litellm observability
categories: technology
published: false
mermaid:
  enabled: true
  zoomable: true
---

<!-- TODO on publish: in Part 1, link Part 2 with post_url (series box, intro "In Part 2", "(see Part 2)", "Next: building for scale", "Stay tuned for Part 2"). -->

<!-- prettier-ignore -->
> **Iterating on the Agentic Platform**, a 3-part series
>
> 1. [Bootstrapping]({% post_url 2026-12-30-iterating-on-the-agentic-platform-part-1-bootstrapping %})
> 2. **Building for Scale** (this post)
> 3. Production Grade (coming soon)
{: .block-tip }

## Recap: where Part 1 left us

- Fast bootstrap on Cloud Run; teams building
- Pain points: oversized services, opaque request cascades, background tasks killed on scale-down

## Moving to Kubernetes

- Why Kubernetes, and why now (control, portability, platform primitives)
- Keeping scale-to-zero: Knative services
- Service mesh (Istio) for routing and policy
- The helper Helm chart as the base every service builds on
- Migration approach: how Cloud Run and K8s services coexisted during the move

## Observability stack

- From nothing (Part 1) to full tracing: DataDog AI Observability
  - ADK SDK configured to integrate with it, plus the LiteLLM integration
- Distributed tracing and spans across agents, tools and MCP calls
- Correlating a single request across services
- From traces to session replay (link to the Primitives post)

## Registries

- Replacing Part 1's hardcoded service URLs with dynamic discovery via the Agent and MCP registries
- Registry of agents and MCP servers: discovery, ownership, versions
- What gets registered, and when (publish-to-registry step of the golden path)

## A model gateway: LiteLLM

- Routing all LLM calls through LiteLLM
- Decoupling agents from models and vendors; keys out of services
- Forcing the move: phased revocation of Vertex AI access from all service accounts
- Cost tracking for the first time, via Langfuse
- Rate limits, retries, failover

## Answering Part 1's problems: tooling, education and a rubric

- Rubric: how to size a service, and when agents belong together vs apart
- Background work: request lifecycle vs long-running tasks; queues and durable execution
- Long-running HTTP requests: Istio timeouts had to be lifted too; Argo Workflows brought in for long-running work
- Centralising the per-repo CI workflows from Part 1
- Templates and reference implementations
- Education: docs, office hours, reviews

## What scale exposed next

- Teaser for Part 3: environments, promotion, RBAC, identity for agents
