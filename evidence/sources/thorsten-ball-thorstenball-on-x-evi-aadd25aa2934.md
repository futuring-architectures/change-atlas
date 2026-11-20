---
id: evi-aadd25aa2934
type: evidence
title: "Thorsten Ball (@thorstenball) on X"
status: active
created_at: 2026-11-20
updated_at: 2026-11-20
tags: ["software-assurance", "code-review", "ai-agents", "workflow-redesign"]
relationships: []
raw_file: "raw/web/2026-11-20-thorsten-ball-thorstenball-on-x.md"
raw_sha256: "70a944bb8cc7656f9638a970354d1c6a33806a30844647039a1d89c124559a4b"
raw_entry_index: 1
raw_line_start: 1
raw_line_end: 78
raw_quote_line_start: 78
raw_quote_line_end: 78
ingested_at: 2026-11-20
source_title: "Thorsten Ball (@thorstenball) on X"
source_url: "https://x.com/thorstenball/status/2123125155568435654"
canonical_url: "https://x.com/thorstenball/status/2123125155568435654"
canonical_url_status: verified
author: "Thorsten Ball"
author_status: verified
publisher: "X (formerly Twitter)"
publisher_status: verified
published_at: "2026-11-18"
date_status: verified
date_source: source_page_metadata
date_precision: day
metadata_checked_at: 2026-11-20
curated_path: []
collection_position: null
global_position: null
claim_extraction_status: complete_with_claims
curator_pin_status: user_supplied
---

# Thorsten Ball (@thorstenball) on X

## Source metadata

- Raw file: `raw/web/2026-11-20-thorsten-ball-thorstenball-on-x.md`
- Raw SHA-256: `70a944bb8cc7656f9638a970354d1c6a33806a30844647039a1d89c124559a4b`
- Raw entry and lines: entry 1, lines 1–78
- Original URL: <https://x.com/thorstenball/status/2123125155568435654>
- Canonical URL: <https://x.com/thorstenball/status/2123125155568435654>
- Author: Thorsten Ball
- Publisher: X (formerly Twitter)
- Publication date: 2026-11-18
- Captured: 2026-11-20
- Capture note: The complete main post occupies raw line 16; the author and handle appear at lines 12–14 and the visible publication date at line 18. Replies, counters, and navigation are not treated as Ball's claims. One reply is truncated, but the main post is complete. The curator's edited selection is preserved verbatim at line 78, separately from the source wording. The observations are Ball's account of informal conversations, not an independently verified survey; proposed tools are not reported implementations or evaluated assurance methods.

## Curated excerpt

> Very few engineers have imagination to come up with better tool. Instead of reviewing code in diffs, line by line, think: if I could wave a magic wand and make tooling disappear, what tooling would I want to gain confidence in this change being correct? […] It’s time to dream big. But seems like most people’s dreams don’t reach further than “this agent works off the tickets assigned to me 10x faster than I can.”

## Atomic claims

### Claim 1

Ball reports that engineers he spoke with in London were moving toward greater use of agents at different paces, without a uniformly committed team among the groups he encountered.

- Classification: `observation`
- Scope: His account of conversations with engineers in London during the preceding few days.
- Date relevance: Report published 2026-11-18, describing recent conversations rather than a longitudinal adoption study.
- Qualification: No sample size, selection method, adoption definition, or team-level data is supplied. The account does not establish that every engineering group is unevenly agent-oriented.
- Raw lines: 16.

### Claim 2

Ball describes becoming deeply oriented toward agents as a one-way shift that people cannot fully understand before experiencing it themselves.

- Classification: `interpretation`
- Scope: His characterization of the experiential transition he calls becoming agent-pilled.
- Date relevance: Interpretation published 2026-11-18.
- Qualification: This is a practitioner framing, not evidence of an irreversible psychological transition, a tested learning sequence, or the inferiority of people who use agents less.
- Raw lines: 16.

### Claim 3

Ball argues that organizations should treat agents as engineering capabilities across the software-development lifecycle rather than merely as tools that write code locally.

- Classification: `normative_position`
- Scope: The organizational scope assigned to coding agents.
- Date relevance: Position published 2026-11-18.
- Qualification: The post does not demonstrate reliable performance across every lifecycle activity, specify decision rights, or justify unrestricted execution authority. The robot-engineer metaphor is a framing, not an established equivalence to a human role.
- Raw lines: 16.

### Claim 4

Ball reports teams overloaded with pull requests and code review while continuing ticket-based processes without corresponding redesign.

- Classification: `observation`
- Scope: His account of the engineering teams discussed in the London conversations.
- Date relevance: Report published 2026-11-18 about current practices.
- Qualification: No queue lengths, review times, defect rates, before-and-after comparison, or causal analysis is supplied. This is not a representative prevalence estimate or proof that agents alone caused the overload.
- Raw lines: 16.

### Claim 5

Ball characterizes agents as the largest development-productivity lever of the preceding thirty years.

- Classification: `interpretation`
- Scope: His comparative assessment of agents' importance for software development.
- Date relevance: Assessment published 2026-11-18.
- Qualification: The superlative is not accompanied by benchmarks, total-cost accounting, historical comparisons, or measured team outcomes. It must not be treated as a quantified productivity result.
- Raw lines: 16.

### Claim 6

Ball recommends using agents to build peripheral tools that improve engineering work even when an engineer doubts the model can produce the desired implementation directly.

- Classification: `normative_position`
- Scope: Tool-building as a use of agents beyond direct production-code generation.
- Date relevance: Recommendation published 2026-11-18.
- Qualification: The post expresses confidence in this capability but supplies no implemented example, tool-quality evaluation, or measured improvement. Tool generation still requires specification, validation, and appropriate access boundaries.
- Raw lines: 16.

### Claim 7

Ball proposes designing assurance tools by first asking what evidence would give confidence that a change is correct, instead of taking line-by-line diff review as the fixed starting point.

- Classification: `normative_position`
- Scope: Goal-first redesign of software-change assurance, selected by the curator.
- Date relevance: Recommendation published 2026-11-18.
- Qualification: Confidence and correctness are not equivalent. The proposal neither demonstrates a sufficient replacement for human review nor removes the need for independent evaluation, risk controls, or responsibility.
- Raw lines: 16.

### Claim 8

Ball proposes an assurance-tool design space including instrumented and traced end-to-end runs, demo videos, production probes, test runs using high-fidelity anonymized production data, and debugging environments that let agents inspect system state through tooling such as MCP.

- Classification: `normative_position`
- Scope: Candidate instruments for gathering evidence about software changes.
- Date relevance: Proposals published 2026-11-18, without implementation dates or evaluation results.
- Qualification: These are suggested possibilities, not demonstrated methods or evidence that any combination suffices. Demonstrations can omit failure paths; production probes, data replays, anonymization, and agent inspection each require separate safety, privacy, coverage, and authorization checks.
- Raw lines: 16.

### Claim 9

Ball criticizes engineering ambitions that stop at an agent completing existing assigned tickets much faster rather than imagining different tools and workflows.

- Classification: `interpretation`
- Scope: His assessment of the ambition he encountered around agent adoption, selected by the curator.
- Date relevance: Interpretation published 2026-11-18.
- Qualification: The claimed lack of imagination is not systematically measured. The tenfold-speed formulation describes a narrow aspiration he criticizes, not an observed benchmark, while redesigned workflows have no comparative outcome in the post.
- Raw lines: 16.

## Relationships

_No relationships recorded._
