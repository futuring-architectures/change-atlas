---
id: qst-9c5469f8a83a
type: question
title: What replaces human review when software exceeds human attention?
status: open
created_at: 2026-07-14
updated_at: 2026-12-05
tags:
  - software-assurance
  - code-review
  - ai-agents
relationships:
  - type: raised_by
    target: "[[does-cheap-code-retire-technical-debt-or-amplify-architectural-debt]]"
  - type: raised_by
    target: "[[software-work-is-shifting-from-code-production-to-orchestration-and-assurance]]"
  - type: raised_by
    target: "[[ai-native-organizational-trust-stack]]"
  - type: raised_by
    target: "[[cognitive-debt]]"
description: "What evidence, controls, and accountability can establish trust when generated production code grows faster than humans can inspect it?"
origin: another_page
---

# What replaces human review when software exceeds human attention?

## Why it matters

The candidate software-work Trend moves people from writing and reading implementation toward specifying intent and evaluating systems. If code volume outgrows human attention, familiar line-by-line review can no longer be the universal trust mechanism. Removing it without a replacement turns faster production into faster accumulation of opaque risk.

## What is currently known

- [[software-work-is-shifting-from-code-production-to-orchestration-and-assurance|The candidate Trend]] documents bounded movement toward loops, integration, and generated code.
- One 2026 source predicts that unread production code will become normal and proposes “code reading coverage” as a tracked safety signal: [[write-only-code-evi-a392d13f6115#Claim 1|Write-Only Code — claim 1]] and [[write-only-code-evi-a392d13f6115#Claim 2|claim 2]].
- An existing Signal reports an agent workflow that replaces review with test iteration: [[agent-workflow-displaces-review-and-planning|An agent workflow displaces human review and planning]].
- MenuGen shows that integration failures and outdated service knowledge can remain outside the code-writing bottleneck: [[vibe-coding-menugen-evi-0ce549d72b42#Claim 2|Vibe coding MenuGen — claim 2]].
- The [[ai-native-organizational-trust-stack|AI-native organizational trust stack]] proposes data, evaluation, governance, learning, and human-judgment layers, but does not establish which assurance techniques are sufficient for generated software.
- [[ai-workslop-shifts-cognitive-labor-to-recipients|The workslop Signal]] shows that nominal review removal can reappear as unplanned downstream verification and repair.
- [[earning-judgment-evi-207760005515#Claim 4|Earning Judgment — claim 4]] proposes an evidence-bearing outer loop: humans decide what deserves attention, inspect diffs, tests, logs, and rationale, approve or block, and carry the consequence.
- [[earning-judgment-evi-207760005515#Claim 5|Earning Judgment — claim 5]] adds wrong logs, explicit eval rubrics, separate specification and verification, and autonomy calibrated to reversibility and consequence.
- Stewart Gloster poses a related capacity problem at the governance layer: decisions about access, automation, and authority may outgrow centralized case-by-case review. She proposes inherited operating controls, with identity, scoped permissions, runtime constraints, observability, and revocation enforcing decisions where action occurs: [[ai-is-making-systems-thinking-more-valuable-evi-d698feaae662#Claim 9|the review-capacity forecast]], [[ai-is-making-systems-thinking-more-valuable-evi-d698feaae662#Claim 7|reusable controls]], and [[ai-is-making-systems-thinking-more-valuable-evi-d698feaae662#Claim 13|enforceable authority]]. This concerns operational authority, not proof that generated code can safely bypass comprehension or independent evaluation.
- [[ai-is-making-systems-thinking-more-valuable-evi-d698feaae662#Claim 19|AI Is Making Systems Thinking More Valuable — claim 19]] separates outcome ownership, authority grants, data ownership, monitoring, stopping power, and responsibility for correction before an incident.
- Ball reports overloaded pull-request review under unchanged ticket-based processes in informal London conversations: [[thorsten-ball-thorstenball-on-x-evi-aadd25aa2934#Claim 4|the scoped review-queue report]]. He proposes asking what evidence would justify confidence in a change before deciding which tools should supply it, including tools built by agents themselves: [[thorsten-ball-thorstenball-on-x-evi-aadd25aa2934#Claim 7|goal-first assurance design]] and [[thorsten-ball-thorstenball-on-x-evi-aadd25aa2934#Claim 6|peripheral tool-building]].
- [[thorsten-ball-thorstenball-on-x-evi-aadd25aa2934#Claim 8|Thorsten Ball on X — claim 8]] adds candidate evidence channels: traced end-to-end execution, demo videos, production probes, anonymized production-data replays, and agent-inspectable debugging environments. These are design proposals, not demonstrated replacements for review; a convincing demonstration need not cover failure paths or establish correctness.

- Wardley proposes [[simon-wardley-on-human-understanding-and-engineering-practice-evi-37ad25f972b7#Claim 10|small deterministic tools shared by people and agents]], [[simon-wardley-on-human-understanding-and-engineering-practice-evi-37ad25f972b7#Claim 13|built in response to repeated diagnostic needs]] and assembled into [[simon-wardley-on-human-understanding-and-engineering-practice-evi-37ad25f972b7#Claim 14|a system-specific tool suite]]. His goal is [[simon-wardley-on-human-understanding-and-engineering-practice-evi-37ad25f972b7#Claim 12|human understanding with less code reading, not AI explanation as a substitute]]. The proposed [[simon-wardley-on-human-understanding-and-engineering-practice-evi-37ad25f972b7#Claim 15|extension of TDD habits]] does not establish that a generated tool or test suite is sufficient assurance.
- Wardley also describes [[simon-wardley-on-human-understanding-and-engineering-practice-evi-37ad25f972b7#Claim 3|dependence on model repair when people lack a diagnostic route]]. His [[simon-wardley-on-human-understanding-and-engineering-practice-evi-37ad25f972b7#Claim 2|report of opaque multimillion-line systems]] is uncorroborated, and he [[simon-wardley-on-human-understanding-and-engineering-practice-evi-37ad25f972b7#Claim 1|has not investigated the cited outages]]. The recovery mechanism therefore remains a hypothesis, not incident attribution.

## Missing or discriminating evidence

- Comparative defect, security, recovery, and maintenance outcomes for reviewed and unread generated code.
- Assurance primitives that test behavior, invariants, provenance, dependencies, and blast radius independently of the generator.
- Evidence about which systems remain too consequential or novel to ship without human comprehension.
- Accountability mechanisms when no person can explain the implementation line by line.
- Evidence that inherited controls enforce intended limits across workflows, including revocation, exception paths, and common failures in shared infrastructure.
- Comparative evidence that generated assurance tools increase justified confidence and detect consequential failures rather than merely produce persuasive traces or demonstrations; include generator–verifier shared blind spots, replay representativeness, privacy, and the risk of production probes.
- Whether maintainers can diagnose, recover, and make safe changes using a tool suite when the generating model is unavailable or wrong, including transfer to someone who did not build the tools. Compare that ability with code reading and model explanations on the same failures.

## Suggested next sources or actions

- Collect production incident reports from agent-generated systems.
- Compare property testing, formal methods, sandboxing, staged rollout, observability, and independent-agent review.
- Track both code-reading coverage and outcome measures so lower review does not become a self-validating efficiency target.
- Compare case-by-case approval with tested reusable constraints and risk-based escalation, while measuring bypasses, intervention effectiveness, and downstream work.
- Start with explicitly specified behaviors, failure classes, and acceptance criteria; compare existing diff review with candidate evidence bundles on the same changes. Include seeded faults and independent outcome checks, total reviewer effort, escaped defects, and recovery costs before reducing review requirements.
- Test system-specific diagnostic tools against independent behavior and fault checks; do not infer correct coverage or human comprehension merely from deterministic execution or lower token use. Wardley's [[simon-wardley-on-human-understanding-and-engineering-practice-evi-37ad25f972b7#Claim 11|hallucination and cost benefits]] are unmeasured claims, not demonstrated properties of the proposed workflow.

## Resolution

_Open. The corpus supplies an outer-loop pattern, calibration practices, and a goal-first assurance-tool design space. System-specific tools add a human-recoverability test, but the evidence does not establish that these controls scale, remain independent, preserve understanding, or provide sufficient assurance for consequential generated systems._

## Relationships

- Also raised by [[cognitive-debt|Cognitive debt]], which separates code correctness from recoverable system understanding.

- Raised by [[software-work-is-shifting-from-code-production-to-orchestration-and-assurance|the candidate shift toward orchestration and assurance]] and the [[ai-native-organizational-trust-stack|AI-native organizational trust stack]].
