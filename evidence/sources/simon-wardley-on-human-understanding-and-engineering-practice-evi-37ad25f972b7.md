---
id: evi-37ad25f972b7
type: evidence
title: "Simon Wardley on human understanding and engineering practice"
status: active
created_at: 2026-12-05
updated_at: 2026-12-05
tags: ["software-engineering", "system-understanding", "cognitive-debt", "deterministic-tools", "practice-change"]
relationships: []
raw_file: "raw/web/2026-12-05-x-any-thoughts-on-the-recent-outages-me-not-something-ive-looked-into-ive-been-b.md"
raw_sha256: "701db527b1e518d4b3c9be33f1e24fbbc1e471b95f67c775c77338fdadeca8f0"
raw_entry_index: 1
raw_line_start: 1
raw_line_end: 166
raw_quote_line_start: 166
raw_quote_line_end: 166
ingested_at: 2026-12-05
source_title: "X : Any thoughts on the recent outages?"
source_url: "https://www.linkedin.com/posts/simonwardley_x-any-thoughts-on-the-recent-outages-share-7532459107220570112-FWYn"
canonical_url: "https://www.linkedin.com/posts/simonwardley_x-any-thoughts-on-the-recent-outages-activity-7532459109988728832-P-lY"
canonical_url_status: verified
author: "Simon Wardley"
author_status: verified
publisher: "LinkedIn"
publisher_status: verified
published_at: null
date_status: unresolved
date_source: null
date_precision: unknown
metadata_checked_at: 2026-12-05
curated_path: []
collection_position: null
global_position: null
claim_extraction_status: complete_with_claims
curator_pin_status: user_supplied
---

# Simon Wardley on human understanding and engineering practice

## Source metadata

- Raw file: `raw/web/2026-12-05-x-any-thoughts-on-the-recent-outages-me-not-something-ive-looked-into-ive-been-b.md`
- Raw SHA-256: `701db527b1e518d4b3c9be33f1e24fbbc1e471b95f67c775c77338fdadeca8f0`
- Raw entry and lines: entry 1, lines 1–166
- Original URL: <https://www.linkedin.com/posts/simonwardley_x-any-thoughts-on-the-recent-outages-share-7532459107220570112-FWYn>
- Canonical URL: <https://www.linkedin.com/posts/simonwardley_x-any-thoughts-on-the-recent-outages-activity-7532459109988728832-P-lY>
- Author: Simon Wardley
- Publisher: LinkedIn
- Publication date: Unresolved
- Captured: 2026-12-05
- Capture note: Wardley's complete post is at raw line 24, with the author at line 18. The reader-facing title is editorial; `source_title` preserves the post's opening prompt rather than the platform title's truncated text and engagement count. The canonical activity URL differs from the supplied share URL; both are retained. The source displays only “6d Edited” at line 20, which does not establish an exact publication or edit date. No day is inferred from that relative label or the activity identifier. The curator pin is preserved separately at line 166. The dialog's “X” is an interlocutor label, not a second independently identified source or the X platform. Comments, including Rik Dryfoos's numerical claims and linked write-up, are outside this source's claim extraction. The Forster novel is a literary analogy, not empirical incident evidence. Wardley expressly says he has not investigated the cited outages; the post is not an incident postmortem.

## Curated excerpt

> The problem is not AI, it's the loss of human understanding. We were on this path long before LLMs appeared, just take a look at the amount of legacy environments in most corporations that people don't understand. This is wrapped up in the practices that we have developed to build a faster craft (and our recent use of LLMs has accelerated this) rather than create an engineering discipline. But this is all normal, practices take time to co-evolve and a few shocks / collapses helps spur the behaviour needed to change them.

## Atomic claims

### Claim 1

Wardley proposes that competitive pressure may encourage companies to change systems at scale without adequate understanding, with AI use encouraging that behavior as one possible explanation for outages.

- Classification: `interpretation`
- Scope: A hypothetical mechanism for unspecified recent service outages.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: Wardley says he has not investigated those outages and allows that they could be random. No named incident, causal analysis, exposure comparison, or attribution to AI is established.
- Raw lines: 24.

### Claim 2

Wardley reports knowing many multimillion-line applications whose specifications, tests, functional proof, and architecture were largely produced or checked by LLMs, with no human understanding or path to understanding, and which are being used, sold, or prepared for sale.

- Classification: `observation`
- Scope: Applications the author says he knows about; deployment states differ across his examples.
- Date relevance: Publication and application dates unresolved; captured 2026-12-05.
- Qualification: This is an uncorroborated practitioner report without named systems, counts, code audits, or a method for assessing human understanding. A generated proof artifact does not establish correctness; plans to sell are not completed deployments.
- Raw lines: 24.

### Claim 3

Wardley describes a recovery dependency in which an opaque generated system can be repaired only by asking the LLM, leaving no human route to diagnosis when that repair attempt fails.

- Classification: `conceptual_claim`
- Scope: A proposed failure mechanism in systems without recoverable human understanding.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: The post supplies no documented recovery attempt, failure probability, or demonstration that all LLM-built systems lack alternative recovery routes. It distinguishes a recovery-capacity risk from proof of an existing incident cause.
- Raw lines: 24.

### Claim 4

Wardley argues that poorly understood corporate legacy environments show that loss of human system understanding predates LLMs.

- Classification: `interpretation`
- Scope: His historical account of corporate software opacity.
- Date relevance: The claimed history predates LLM use; publication date unresolved, captured 2026-12-05.
- Qualification: The post provides no historical series, organizational sample, or comparison of old and new systems. It does not imply that every legacy environment is opaque or that AI introduces no new risks.
- Raw lines: 24.

### Claim 5

Wardley attributes the understanding problem to practices optimized for faster software craft rather than an engineering discipline, and argues that recent LLM use accelerates that existing trajectory.

- Classification: `interpretation`
- Scope: His distinction between production speed and practices that sustain system understanding.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: The post does not operationalize craft versus engineering or compare the effects of specific practices. It argues against making AI the sole cause, not that models and their limitations cannot contribute to failure.
- Raw lines: 24.

### Claim 6

Wardley frames engineering practices as co-evolving with technical capability over time, with shocks or collapses potentially prompting behavioral change.

- Classification: `conceptual_claim`
- Scope: A proposed relationship between technical change, practice adaptation, and failure feedback.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: No historical comparison or learning outcome establishes that shocks are necessary, sufficient, or better than preventive experimentation. Adaptation can fail or arrive after irreversible harm.
- Raw lines: 24.

### Claim 7

Wardley expects more outages.

- Classification: `prediction`
- Scope: Unspecified future outages in the market discussed by the post.
- Date relevance: Forecast captured 2026-12-05; publication date and forecast horizon unresolved.
- Qualification: No incident baseline, geography, system class, probability, or time horizon is specified. The forecast does not establish that outage frequency has already risen or that AI caused any increase.
- Raw lines: 24.

### Claim 8

Wardley welcomes outage shocks as a means by which markets change behavior and practices.

- Classification: `normative_position`
- Scope: His assessment of failure-driven learning during technological transition.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: The post does not evaluate who bears losses, necessary safeguards, or a less harmful learning counterfactual. This is a contested position about the value of shocks, not evidence that outages are harmless or authorization to induce them.
- Raw lines: 24.

### Claim 9

Wardley recommends continuing AI development while changing practices to preserve human system understanding rather than treating a halt to AI as the remedy.

- Classification: `normative_position`
- Scope: His response to the proposed loss-of-understanding mechanism.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: The recommendation is not a blanket case for unrestricted deployment. The post does not define acceptable risk or show that every system can safely accelerate with currently available controls.
- Raw lines: 24.

### Claim 10

Wardley proposes using LLMs to build small deterministic tools that both people and LLMs can use in feedback loops to maintain or improve human understanding while accelerating engineering.

- Classification: `normative_position`
- Scope: System-specific tooling for AI-assisted software development.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: No tool implementation, evaluation, or comparative learning outcome is supplied. Deterministic execution does not guarantee a correct specification, useful representation, independent validation, or retained human understanding.
- Raw lines: 24.

### Claim 11

Wardley claims that using those deterministic tools can remove the impact of hallucinations and reduce token costs.

- Classification: `interpretation`
- Scope: Claimed benefits of his tooling proposal.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: No baseline, cost accounting, or error comparison is supplied. Determinism can constrain a bounded operation but does not eliminate errors in tool design, input selection, interpretation, or the surrounding model-driven workflow.
- Raw lines: 24.

### Claim 12

Wardley argues for maximizing human system understanding through system-specific deterministic tools while minimizing code reading, rejecting AI explanations of code as a sufficient substitute for that understanding.

- Classification: `normative_position`
- Scope: The epistemic goal and interface of software-development practice.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: This is not a comparative demonstration that code reading is universally ineffective or that explanations cannot help. Less reading is valuable only if people can still test, diagnose, contest, and change the system appropriately.
- Raw lines: 24.

### Claim 13

Wardley recommends treating repeated needs to read code to solve a problem as prompts to build a small diagnostic tool alongside the application.

- Classification: `normative_position`
- Scope: A proposed habit for identifying recurring tooling gaps.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: Repetition is a heuristic, not evidence that every code-reading problem has a worthwhile tool solution. Tool-building, maintenance, assurance, and changing system context also have costs.
- Raw lines: 24.

### Claim 14

Wardley describes a contextual development environment as a suite of small tools designed for the particular system rather than a generic code-reading interface.

- Classification: `conceptual_claim`
- Scope: His proposed system-specific tool-suite architecture.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: The post outlines an architecture but supplies no named implementation, integration specification, portability result, or measured development benefit.
- Raw lines: 24.

### Claim 15

Wardley proposes extending the habit of building tests in test-driven development into building small tools for development and system understanding.

- Classification: `normative_position`
- Scope: An analogy between test construction and diagnostic-tool construction.
- Date relevance: Publication date unresolved; captured 2026-12-05.
- Qualification: The TDD analogy motivates a design practice; it does not demonstrate that tests and diagnostic tools are interchangeable or establish the proposed suite's correctness, adoption, or effectiveness.
- Raw lines: 24.

## Relationships

_No relationships recorded._
