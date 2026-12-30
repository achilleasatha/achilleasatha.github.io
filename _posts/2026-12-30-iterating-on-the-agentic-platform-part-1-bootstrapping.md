---
layout: post
title: "Iterating on the Agentic Platform, Part 1: Bootstrapping"
date: 2026-12-30 00:00:00
description: how we bootstrapped a minimal agentic platform in a couple of days on Cloud Run, and what broke once teams started building on it
tags: agentic-platform-series platform-engineering ai agents mcp cloud-run gcp
categories: technology
published: true
mermaid:
  enabled: true
  zoomable: true
---

<!-- prettier-ignore -->
> **Iterating on the Agentic Platform**, a 3-part series
>
> 1. **Bootstrapping** (this post)
> 2. Building for Scale (coming soon)
> 3. Production Grade (coming soon)
>
> I've partly discussed the end state in my previous post, [From Primitives to Golden Paths in the Agentic Era]({% post_url 2026-01-31-from-primitives-to-golden-paths %}). The aim of this series is to look at the iterations that got us there.
{: .block-tip }

As 2026 is coming to an end (and I realise it's almost been a whole year since the last post) I was looking back at how far the Agentic Platform I had been working on for the last ~18 months had come.

Sadly, as of last month I've moved on to a new role and had to leave all of this behind. Part of me feels like there was so much unfinished work that I never got around to. But I also know that we built a great team around the platform that will carry on for a long time.

While excited for what lies ahead (and yes there's a lot more agentic work going on in the new role), I wanted to take some time to distill a few lessons learnt from the journey. This is a 3-part series that is not so much focused on the platform itself. Instead, it's more focused on the learnings from transitioning between the 3 major iterations of the platform we had, in terms of maturity.

I'm sure anyone with exposure to tech has seen the common analogies of "building a plane while flying it" or the typical agile vs waterfall approach to building:

{% include figure.liquid loading="eager" path="assets/img/agile-vs-waterfall.jpg" class="img-fluid rounded z-depth-1" alt="Waterfall builds a car part by part, delivering nothing usable until the end; iterative delivers a skateboard, scooter, bike and motorbike before the car" %}

and there certainly is some truth in them. However, what I think is often left out is how we can make step change transitions smoothly. As platform engineers we often have to replace a legacy system, introduce a new process or make a potentially breaking change without causing disruption to the rest of the ecosystem or upstream and downstream services.

There are a number of tools and techniques that can help us here that have been refined over the years. None of those are unique or novel, but I wanted to cover how some of those worked out for us.

In Part 1 I'll cover the very early stages of us bootstrapping the platform (and the teams around it). I'll also talk a bit about key blockers, limitations and issues we ran into, due to technical constraints and/or lack of maturity, vision, or just building scrappy prototypes while cutting all the corners.

In Part 2 I'll discuss how the majority of the platform was re-built on a more scalable and enterprise-ready foundation (having proven the initial business case, secured funding and already onboarded a handful more teams to work on projects on the platform).

In Part 3 I'll discuss the things we left last but were still critical pieces to deliver a robust, mature, production-grade platform. Some of those were deferred because they were not vital in early stages and some because they were gnarly problems that were avoided, blocked by other teams (e.g. legal, procurement) or lacked clarity (endless alignment sessions).

## Breaking ground

One of the initial use cases for the business when LLMs started entering the scene was a workflow automation: document processing that went through a long, complex pipeline and consumed a lot of human time.

A couple of iterations had been spun off in separate projects to solve this problem without much success. I had been involved in one of those, and I think the lack of success was partly due to misaligned expectations, a misguided approach to solving the problem and also LLMs still being in their early days and not particularly reliable.

When the agentic scene started picking up some momentum this use case was surfaced again. A team was scrambled together and we set off to find out if we could give this problem a better solution with our learnings and new technologies at hand.

At this stage, the goal was 2-fold. Give the teams something real to build on immediately, and use the time we bought ourselves to understand what the business and the developers actually needed in the long run.

This would help us scope the requirements and draft a plan. To get there fast we leaned on as much off-the-shelf, vendor-managed tech as we could and kept ops to the bare minimum.

## The architecture

The setup was about as simple as it gets. A GitHub Actions workflow built the image and pushed it to Google's Artifact Registry, and from there it got deployed to Cloud Run, which scaled up as requests came in and back down to zero when idle. In front of that sat API Gateway (routing and API key verification), and we ran our own VPC, with a self-managed domain and DNS running through Cloud DNS. Only the Cloud Run services were exposed publicly; databases and other internal resources were private by default.

We did have full IaC from day one (Terraform on TFC, plus Terragrunt). A big part of that was a shared sandbox environment that let platform engineers iterate on infra changes locally and quickly. We launched with a single environment, really just pushing an image out to Cloud Run, and added a dev / prod split along the way (branch based, not GitOps).

All in, we had usable infra within 1-2 days. And the developer teams built their PoC in under a week, deployed it and tested it with users.

```mermaid
graph LR
    Dev[Developer push] --> GHA[GitHub Actions]
    GHA --> AR[Artifact Registry]
    AR --> CR[Cloud Run services]
    Client[Client] --> DNS[Cloud DNS / custom domain]
    DNS --> GW[API Gateway]
    GW --> CR
    CR -->|HTTP + API key| CR
    CR -->|HTTP + API key| MCP[MCP servers on Cloud Run]
```

This initial PoC demonstrated the capability. It comprised a small collection of agents and MCP servers, showcasing how they could interoperate, make tool calls, connect to MCP servers and talk to each other. The agents were mostly custom logic built on Google's ADK.

A service in this world was practically a FastAPI app that exposed one or more agents. Some agents were internal only, meaning they could only be invoked indirectly by another agent or as a step in a workflow triggered by an API call. We did not adopt or implement the A2A protocol (yet). Agents just made plain HTTP calls to the API exposed by each service, with the URLs of the other services hardcoded in each service's config.

Model access was equally straightforward: direct Vertex AI calls, or direct calls to external vendors with API keys (OpenAI, Anthropic). No cost tracking whatsoever was implemented at this point (apart from the budgets associated with the GCP project or the API keys).

At this point there was no platform per se. The teams started with nothing, so we bootstrapped from zero alongside them. For the initial PoCs we wrote the Dockerfile and the GitHub Actions build-and-push workflow in each team's repo ourselves, and worked out the patterns together with them as we went. Those were centralised later on, as we started moving towards the next iteration of the platform.

A lot of things were consciously pushed back and left out at this stage. Security was minimal. The Cloud Run services were publicly exposed and per-service API keys were the only AuthN/Z in place. If an agent needed to call another agent or MCP server, we loaded the relevant keys as secrets into its Cloud Run instance.

Our observability was just what Cloud Run gives you off the shelf: stdout logs from our containers and platform metrics. No traces, no spans, no request correlation, nothing. Given we usually ran the collection of agent(s) and MCP server(s) aimed at accomplishing a particular task as a single container, this was acceptable. We did not have to deal with fan-out and cascading calls between agents and MCP servers a lot yet (though this became a significant problem shortly after in our journey). At this stage we also weren't really running a full microservice architecture yet.

For simplicity's sake everything was stateless for now, no memory & no persistence. Agents were ephemeral, and when an instance scaled down everything was gone.

## What worked

The extreme simplicity meant we had something to work with almost straight away. A couple of developer teams were unblocked to go and start experimenting with how agents could automate long, complex workflows, and the setup held up for a few weeks / months, buying the platform team time to start building a much more robust foundation.

This 2nd attempt at the initial use case worked, but it was clunky.

## What broke

Some developers clumped too many agents onto a single service, and there was no transparency on how a request cascaded through the agents inside a single running Cloud Run instance.

Some agents kept background tasks running after the request lifecycle had completed. For example, a 200 would be returned to the incoming request and the instance would get queued for scale down after a grace period, with those background tasks still running.

Then there were the long-running HTTP requests (~30-60 mins) hitting Cloud Run's request timeout. We lifted it all the way to the 60 min ceiling, and still hit it! Long-running work belongs in a queue, a workflow or a background job, not an open HTTP request. This was something we started addressing in the next iteration of the platform (see Part 2).

For the first use case, all of this meant long-running work often got interrupted or shut down, work was lost and users got frustrated and had to restart. We hadn't addressed durability, retries, agent memory or artefact persistence.

A lot of these were implementation issues on the developer side, but as a platform team we needed to provide tooling, education and a rubric for how they can and should be addressed.

## What we learnt

I think the biggest learning at this phase was around agent usage patterns. It's very spiky. Someone delegates a task, the agent needs to do work, might wake up a bunch of other agents and MCP servers and spike resource utilisation for seconds, minutes or an hour. Then it all dies down until another user shows up, which might be soon after or might be next week. We didn't want any of the resources constantly idling and incurring costs.

This led us to seriously consider a serverless option for the next iteration. We had worked with KEDA before and found it quite difficult / clunky to use and implement, so we were keen to explore an alternative. Since Cloud Run is built on Knative, we were practically already running on it, just abstracted away from it. Naturally we explored this extensively for the next iteration of the platform.

The teams also learnt a lot about making their agents more effective: smaller loops, exporting and consuming artefacts between steps, not trying to 1-shot everything, splitting responsibilities between agents and understanding agent orchestration patterns. Those are agent-specific learnings rather than platform-specific though, so they deserve a post of their own (at some point...).

## Next: building for scale

In Part 2 I'll cover how we rebuilt on a more scalable foundation: migrating to Kubernetes, building out an observability stack, creating registries, and routing LLM calls through LiteLLM to abstract away from models and vendors.

At this stage the platform (if one can even call it that) didn't have much of a surface area. And most of the things we wanted to replace we could build and run in parallel without creating friction or causing issues for users. But as we go deeper into the next part, I'm sure it will become a lot more evident that migrations get progressively harder, more complex and more time-consuming, and that managing the interconnected web of dependencies (even with microservices) can be painful.

Stay tuned for Part 2.
