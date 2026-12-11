---
title: "Eclipse Foundation Launches AI Registry: A Vendor-Neutral Trust Layer for AI Agent Components"
summary: "On 8 December 2026, the Eclipse Foundation announced the beta launch of AI Registry, an open source, vendor-neutral registry that helps developers discover, inspect and manage trust in AI agent components — MCP servers, Agent Skills, Agent Plugins, A2A agents and sandbox extensions — listing over 1,500 components from more than 100 upstream sources."
date: "2026-12-09"
category: "ai-tools"
tags:
  - "Eclipse Foundation"
  - "AI Registry"
  - "MCP"
  - "AI agents"
  - "Open source"
sourceName: "Eclipse Foundation Newsroom — Eclipse Foundation launches vendor-neutral AI Registry to bring transparency and trust to the AI agent ecosystem"
sourceUrl: "https://newsroom.eclipse.org/news/announcements/eclipse-foundation-launches-vendor-neutral-ai-registry-bring-transparency-and"
---

## What Eclipse announced

On 8 December 2026, the Eclipse Foundation announced the beta launch of AI Registry, a new open source, vendor-neutral registry for AI agent components. It is a shared discovery and trust layer: instead of hunting across scattered ecosystems to find an MCP server, an Agent Skill or a plugin — and guessing who stands behind it — developers can look it up in one place, see who published it, and see which organisations have approved it.

The registry is aimed at a problem every student who has wired an AI coding agent to external tools has already met: agents now reach code, files, APIs and enterprise systems, so each third-party component an agent loads is also a trust decision. AI Registry brings publisher information, provenance and independent approval decisions together so those decisions can be inspected, compared and reused.

## Five component types at launch

At launch, AI Registry supports five types of AI agent components:

- **Model Context Protocol (MCP) servers:** Connect AI agents to external tools, services, and data sources.
- **Agent Skills:** Package instructions and supporting resources that extend agent capabilities.
- **Agent Plugins:** Bundle agent capabilities into reusable packages.
- **Agent-to-Agent (A2A) agents:** Enable communication and collaboration between AI agents.
- **Sandbox extensions:** Add tools and features to sandboxed agent environments, such as Eclipse Enclave and Docker Sandboxes.

At launch, the registry lists over 1,500 AI agent components from more than 100 upstream sources, including the official MCP Registry. It does not replace existing repositories or host the underlying components — it indexes them and makes them discoverable through shared infrastructure.

## How trust works: approvals, not a single authority

The core idea is that no single authority decides what is trustworthy. Organisations can publish their own approval decisions and choose whose approvals they recognise, and those decisions can be reused across AI tools. The announcement describes several practical capabilities this enables:

- **Transparent provenance:** Developers can see where a component originates, who publishes it, and which organisations have approved it.
- **Reusable approvals:** Organisations can publish their own approvals and recognise those from selected third parties, reducing the need to repeat security reviews across teams and tools.
- **Version-aware approvals:** Approvals can track the latest version or reference specific versions and source revisions, helping organisations identify changes that have not been reviewed.
- **Consistent governance:** Enterprises can use shared approval information to maintain consistent policies across AI development environments and, where supported, control which components developers and AI agents can install.
- **Source-level approvals:** Organisations can approve an entire publisher-controlled catalogue or collection, allowing newly published components from that source to be automatically covered by their chosen approval policy.

Organisations already publishing their own approvals include Amazon Web Services, Docker, EclipseSource, TypeFox, the MOSAICO consortium, OPCoach and the Eclipse Theia project.

One important limit, stated in the announcement itself: AI Registry complements existing security assessments rather than replacing them, and it does not declare any component universally safe. An approval in the registry is a signal about who reviewed something — not a guarantee.

> "As AI agents become more capable and gain access to a growing range of tools and services, developers and organisations need better ways to understand what they're using and who stands behind it," said Mike Milinkovich, Executive Director of the Eclipse Foundation. "AI Registry makes provenance and independent approval decisions transparent and reusable across the ecosystem. Rather than asking everyone to rely on a single authority to determine what's trustworthy, we're giving organisations the infrastructure to make their own decisions, while supporting an open and interoperable AI ecosystem."

## Why this matters for engineering students

If you are building agents for a final-year project — the kind of project where an agent calls tools, reads files and talks to other agents — the registry is directly useful in three ways. First, it is a discovery shortcut: one search across MCP servers, skills and plugins instead of trawling separate registries and GitHub repositories. Second, it teaches a professional habit: checking provenance and approvals before letting an agent run a component that touches your code or data. Third, it is open infrastructure you can inspect and contribute to — the source code, schemas and validation infrastructure are developed openly under the Eclipse Public License 2.0.

The registry is also built on the Eclipse Foundation's experience operating Open VSX, the vendor-neutral extension registry that has become shared infrastructure for many of today's AI-powered coding environments. AI Registry brings that same vendor-neutral governance model to the agent-component world.

## Already in the IDE

Developers can use the AI Registry website at ai-registry.org to discover components, inspect publisher and approval information, and access installation instructions for compatible tools. A public API enables integration into other development environments.

The integration is already live in Eclipse Theia: since Theia 1.73, developers have been able to discover and install MCP servers and Agent Skills directly within the IDE, alongside traditional extensions from Open VSX, and subsequent releases have expanded this integration to support Agent Plugins.

## Beta status and availability

AI Registry is available in beta at ai-registry.org. The announcement does not state any pricing — it is open source infrastructure released under the Eclipse Public License 2.0, so the cost is the effort of running and integrating it, not a licence fee. Because it is a beta, expect the catalogue and the API to keep evolving; the registry's own announcement invites developers, component publishers, tool providers and organisations to explore integration opportunities and contribute.

## Sources

- [Eclipse Foundation Newsroom — Eclipse Foundation launches vendor-neutral AI Registry to bring transparency and trust to the AI agent ecosystem](https://newsroom.eclipse.org/news/announcements/eclipse-foundation-launches-vendor-neutral-ai-registry-bring-transparency-and)
- [AI Registry](https://ai-registry.org)
