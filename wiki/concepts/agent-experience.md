---
id: con-a9cad3cc483c
type: concept
title: Agent experience
status: candidate
created_at: 2026-07-14
updated_at: 2026-11-20
tags: ["ai-agents", "interfaces", "software-design"]
relationships:
  - type: raises_question
    target: "[[which-ai-interfaces-preserve-human-agency]]"
  - type: supports
    target: "[[capability-to-architecture-loop]]"
  - type: qualified_by
    target: "[[agentic-participants-and-agentic-markets]]"
description: "The usability of a tool, platform, or protocol from the perspective of an AI agent acting under human authority."
evidence:
  - "[[introducing-ax-why-agent-experience-matters-evi-effc684d312e#Claim 1]]"
  - "[[introducing-ax-why-agent-experience-matters-evi-effc684d312e#Claim 2]]"
  - "[[automating-software-engineering-evi-7ef15bf9b270#Claim 1]]"
  - "[[previously-unmanufacturable-evi-4d49249b45d7#Claim 3]]"
  - "[[previously-unmanufacturable-evi-4d49249b45d7#Claim 4]]"
  - "[[previously-unmanufacturable-evi-4d49249b45d7#Claim 5]]"
  - "[[agents-and-their-better-half-evi-f032128a8cc6#Claim 3]]"
  - "[[agents-and-their-better-half-evi-f032128a8cc6#Claim 12]]"
  - "[[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 3]]"
  - "[[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 7]]"
  - "[[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 16]]"
  - "[[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 21]]"
  - "[[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 29]]"
  - "[[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 30]]"
---

# Agent experience

## Definition

Agent experience is the degree to which an AI agent can discover, interpret, operate, and verify a tool or service. It includes machine-readable interfaces, predictable state, permissions, error feedback, observability, and the handoff through which a human can inspect or redirect action.

Agent-mediated products can invert familiar interface design: the person receives a simpler intent surface while the product exposes richer schema, documentation, permissions, and failure behavior to the agent. This is a redistribution of complexity rather than its removal.

Interface bypass is not software replacement. Hepburn separates records, governing rules, human interaction, interpretation, and action into functions that can be recombined while specialist systems remain useful: [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 3|the optional-interface forecast]] and [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 30|functional unbundling]]. A service may be invoked without its usual interface, or present an interactive surface inside an agent environment; the essay reports MCP Apps as an example of the latter, not proof of headless adoption: [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 21|embedded interaction]].

## Provenance

Mathias Biilmann names “AX” as an analogue to developer and user experience. Andrej Karpathy's software-engineering account adds the missing human side: an agent-compatible environment must also make oversight, nudging, and debugging workable. Tomasz Tunguz describes the complementary product-design inversion: natural language simplifies the end-user surface while applications become more explicit and evaluable for agents.

## Aliases and related terms

- AX
- Agent usability
- Machine-operable interface
- Agent-compatible infrastructure

## Distinctions and contested meanings

- Optimizing for agent access is not equivalent to removing human control.
- Agent experience is wider than an API: it includes feedback, authorization, recovery, and evaluability.
- Human-facing simplicity can require greater agent-facing complexity; hiding that complexity from the person does not make its consequences disappear.
- A tool can be easy for an agent and unsafe for the person represented by that agent.
- Agent compatibility may concentrate power in dominant personal-agent layers even as it opens individual services.
- Agent access and adaptive negotiation are different capabilities. A seller can expose a usable catalogue or API while still limiting a buyer agent to predetermined offers. [[agentic-participants-and-agentic-markets|Agentic participants and agentic markets]] distinguishes that participation from an interaction that changes what can be offered.
- Technical operability is not commercial openness. A provider can support a common protocol while restricting connections, capabilities, or prices: [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 16|open protocol versus access terms]].
- Retrieval, contextual understanding, and authority to act are separate. A connection should not silently turn retrieved material into trusted fact or read access into action authority; inspection and reversal need deliberate design: [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 7|the three-way distinction]] and [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 29|trust, action, and intervention]].

## Evidence

- [[introducing-ax-why-agent-experience-matters-evi-effc684d312e#Claim 1|Introducing AX — claim 1]] forecasts penalties for tools agents cannot use.
- [[introducing-ax-why-agent-experience-matters-evi-effc684d312e#Claim 2|Introducing AX — claim 2]] forecasts adoption advantages for agent-compatible tools.
- [[automating-software-engineering-evi-7ef15bf9b270#Claim 1|Automating software engineering — claim 1]] adds human oversight and debugging to the interface problem.
- [[previously-unmanufacturable-evi-4d49249b45d7#Claim 3|Previously Unmanufacturable — claim 3]] forecasts natural language as an intent layer over application-specific grammars.
- [[previously-unmanufacturable-evi-4d49249b45d7#Claim 4|Previously Unmanufacturable — claim 4]] identifies the paired design inversion: a simple human surface depends on a richer, safer agent harness.
- [[previously-unmanufacturable-evi-4d49249b45d7#Claim 5|Previously Unmanufacturable — claim 5]] moves documentation and agent evaluation into application product design.
- [[agents-and-their-better-half-evi-f032128a8cc6#Claim 3|Agents and their better half — claim 3]] describes richer buyer intent meeting static supply; [[agents-and-their-better-half-evi-f032128a8cc6#Claim 12|claim 12]] makes mutually constructed offers a separate coordination mechanism.
- [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 3|Built to Be Bypassed — claim 3]] forecasts optional interfaces without redundant software; [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 30|claim 30]] separates the bundled functions, and [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 21|claim 21]] reports embedded interaction as another possibility.
- [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 16|Built to Be Bypassed — claim 16]] separates protocol support from commercial access; [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 7|claim 7]] distinguishes records, context, and authority, while [[built-to-be-bypassed-evi-c25f7c4ac8eb#Claim 29|claim 29]] requires deliberate trust and intervention rights.

## Relationships

- Raises [[which-ai-interfaces-preserve-human-agency|Which AI interfaces preserve human agency?]].
- Informs the interface-and-assurance step of the [[capability-to-architecture-loop|Capability-to-architecture loop]].
- Qualified by [[agentic-participants-and-agentic-markets|the distinction between agentic participants and markets]], which separates operability from adaptive offer formation.
