# Change Atlas Log

Append-only record of ingestion, reconciliation, linting, and system operations. Git records exact diffs; this log records their purpose.

## [2026-07-13] system | Phase 1 foundation

- Established repository structure, schemas, templates, deterministic CLI, and validation tests.
- Performed no corpus ingestion or synthesis.

## [2026-07-13] system | Complete Evidence provenance metadata

- Required raw file, SHA-256, logical entry index, inclusive line range, and ingest date on every Evidence record.
- Added deterministic raw existence, checksum, coordinate, and ingest-date validation.
- Performed no corpus ingestion or synthesis.

## [2026-07-13] bootstrap | Install raw anthology and structural auditor

- Moved the unchanged anthology into `raw/` with SHA-256 `473b5c17a3d13a184a181dd55a47956c0a1b0dddb4fb8d5652e5077113cb2f6f`.
- Added a deterministic, report-only structural audit command.
- Audited 686 entries across four H1 domains and 16 H2 collections: 685 quote bodies, one blocking missing-quote error, and seven recoverable warnings.
- Performed no Evidence generation or Wiki synthesis.

## [2026-07-13] bootstrap | Finalize corrected raw anthology

- Corrected the malformed heading for entry 562 and supplied the curated quotation for entry 563 before Evidence generation.
- Established the revised raw anthology baseline with SHA-256 `42794efb22e69cef120d7cf5812b79e06dfbeca9904fde60916de94fe2bd036a`.
- Re-audited 686 entries: 686 quote bodies, zero blocking errors, and six recoverable warnings.
- Performed no Evidence generation or Wiki synthesis.

## [2026-07-13] bootstrap | Plan corpus and generate Rules Evidence pilot

- Assigned deterministic Evidence IDs and destinations to all 686 audited entries without duplicating quote bodies in the ingestion plan.
- Generated 13 provenance-complete draft Evidence records for `🔮 After the Internet → 👩‍⚖️ Rules` (global entries 228–240).
- Added exact quote coordinates and validation against the immutable raw excerpt, plus overwrite protection and an active-Evidence claim-anchor gate.
- Preserved the original editorial hierarchy and ordering in the Evidence index.
- Left all pilot records in `draft`; performed no claim extraction, manifest completion, or Wiki synthesis.

## [2026-07-13] evidence | Review and activate Rules pilot

- Reviewed all 13 Evidence records in `🔮 After the Internet → 👩‍⚖️ Rules` and activated the completed batch.
- Extracted 30 atomic claims: four observations, 13 interpretations, nine conceptual claims, and four normative positions; extracted no predictions.
- Recorded one deliberate `complete_no_claims` result for a question-only excerpt rather than converting open questions into assertions.
- Added validation for claim-review state, classification vocabulary, sequential anchors, matching headings, and required scope, date-relevance, and qualification fields.
- Registered entries 228–240 in the manifest; the anthology remains `partial` at 13 of 686 entries.
- Performed no source-metadata recovery or Wiki synthesis.

## [2026-07-13] evidence | Recover Rules source metadata

- Checked the 13 original source pages for canonical URL, author, publisher, and publication date.
- Verified publication dates for 12 records; recorded the Locus Magazine date as inferred because the original page blocked access.
- Marked Kevin Kelly's authorship as inferred from site identity; verified the remaining accessible author and publisher values from their source pages.
- Propagated recovered dates into all 30 claim date-relevance fields without changing excerpts or normalized claim meaning.
- Added validation for verified, inferred, and unresolved source metadata, including date source and precision.
- Performed no Wiki synthesis.

## [2026-07-14] synthesis | Create first Rules Wiki map

- Synthesized the 30 reviewed claims in `🔮 After the Internet → 👩‍⚖️ Rules` into one Hub, two candidate Signals, three candidate Concepts, one candidate Framework, one open Debate, and three open Questions.
- Preserved the distinction between observations, interpretations, conceptual claims, and normative positions in the Wiki prose and citations.
- Added reciprocal typed relationships only where the pilot supported a specific semantic edge.
- Promoted no Trend because the batch lacks multiple independent, defensibly dated Signals for a directional claim.
- Marked uncertainties in event timing, source independence, category boundaries, and one-sided normative coverage for later reconciliation and linting.

## [2026-07-14] system | Adopt portable claim-heading links

- Replaced HTML claim anchors and classification-bearing claim headings with stable `Claim N` Markdown headings.
- Updated canonical Evidence citations to target the exact heading text while preserving claim numbers and reader-facing aliases.
- Extended validation to resolve Markdown headings as internal link targets and require sequential `Claim N` headings on reviewed Evidence.
- Updated Wiki templates, fixtures, tests, and operating guidance so future synthesis uses the portable heading convention.

## [2026-07-14] evidence | Review and activate Paradigms collection

- Recovered publication provenance for 105 Evidence records in `🔮 After the Internet → ⚡ Paradigms`, preserving partial precision and explicit recovery methods where original pages had migrated or disappeared.
- Extracted and classified 210 atomic claims while preserving the distinction between observations, interpretations, predictions, normative positions, and conceptual claims.
- Registered entries 53–157 in the manifest; the anthology remains `partial` at 183 of 686 entries.

## [2026-07-14] synthesis | Create Paradigms Wiki map

- Synthesized the reviewed collection into one Hub, three candidate Signals, one candidate Trend, four candidate Concepts, two candidate Frameworks, three open Debates, and three open Questions.
- Updated three existing Wiki pages with reciprocal relationships and new Evidence where the Paradigms collection refined prior Rules and Networks synthesis.
- Scoped the candidate software-work Trend to dated 2025–2026 cases and recorded hidden human labor as a counter-signal rather than generalizing forecasts into observations.
- Assessed three relevant existing synthesis-backlog propositions and opened three stable new propositions for later collections.

## [2026-07-14] evidence | Review and activate Culture collection

- Recovered source metadata for 70 Evidence records in `🔮 After the Internet → 👯 Culture`, retaining partial date precision and explicit inference where original pages had migrated or metadata remained incomplete.
- Extracted and classified 140 atomic claims while preserving the distinction between observations, interpretations, predictions, normative positions, and conceptual claims.
- Registered entries 158–227 in the manifest; one non-material source-author field remains unresolved and is recorded rather than invented.

## [2026-07-14] synthesis | Create Culture Wiki map

- Synthesized the reviewed collection into one Hub, three Signals, three Concepts, one Framework, two Debates, and two Questions.
- Updated eight existing Wiki pages with reciprocal typed relationships or additional Culture Evidence where the collection refined Networks and Paradigms synthesis.
- Promoted no Trend because the collection is dominated by interpretations, concepts, normative positions, and forecasts rather than comparable repeated observations across time.
- Assessed four relevant synthesis-backlog propositions and opened two stable propositions for later creator, organization, and learning collections.

## [2026-07-14] evidence | Review and activate Ecosystems collection

- Recovered source metadata for 16 Evidence records in `🧰 Nature of the Firm → 🌍 Ecosystems`, preserving inferred metadata for migrated pages and one unresolved publication date.
- Extracted and classified 32 atomic claims while keeping prescriptions, forecasts, observations, concepts, and interpretations distinct.
- Registered entries 241–256 in the manifest; anthology progress reached 199 of 686 entries.

## [2026-07-14] synthesis | Create Ecosystems Wiki map

- Synthesized the collection into one Hub, three Signals, four Concepts, one Framework, and two Questions; promoted no Trend from heterogeneous cases.
- Expanded Participation is infrastructure and the platform-antitrust Debate with ecosystem contribution, dynamic competition, monopoly-rent, and infrastructure-repurposing evidence.
- Added the Ecosystem boundary audit to trace contribution, dependency, coordination, control, capture, rights, and recourse beyond the formal firm.
- Assessed six relevant synthesis-backlog propositions and opened two stable propositions for later organization, architecture, gameplay, and transition collections.

## [2026-07-14] evidence | Review and activate Nature of the Firm Culture collection

- Recovered source metadata for 30 Evidence records in `🧰 Nature of the Firm → 👯 Culture`, including original dates for migrated sources and one explicitly unresolved publication date.
- Extracted and classified 60 atomic claims while preserving observations, interpretations, predictions, normative positions, and conceptual claims.
- Registered entries 290–319 in the manifest; anthology progress reached 262 of 686 entries.

## [2026-07-14] synthesis | Create Nature of the Firm Culture Wiki map

- Synthesized the collection into one Hub, three Signals, three Concepts, two Frameworks, one Debate, and two Questions; promoted no Trend from heterogeneous cases and forecasts.
- Framed culture as an emergent operating system and made its leadership levers inspectable through the Culture influence stack.
- Added a collaboration-architecture Framework that distinguishes focused work, asynchronous coordination, co-acting groups, and stable teams while preserving apprenticeship and meaning as explicit design needs.
- Assessed seven relevant synthesis-backlog propositions and opened two stable propositions for later creator and learning collections.

## [2026-07-14] evidence | Review and activate Creator Communities collection

- Recovered source metadata for 15 Evidence records in `🧑‍🎨 Power to Creators → 🤝 Communities`, preserving one unresolved date and one year-only date.
- Extracted and classified 30 atomic claims and registered entries 333–347; anthology progress reached 277 of 686 entries.

## [2026-07-14] synthesis | Create Creator Communities Wiki map

- Synthesized the collection into one Hub, three Signals, three Concepts, one Framework, one Debate, and one Question; expanded two existing Concepts with reciprocal links.
- Added the Community sustainability audit to trace contribution, finite attention, decision rights, rewards, care, continuity, exit, and recourse.
- Promoted no Trend from selected cases and forecasts; assessed four inherited propositions and opened two stable propositions for later creator and learning collections.

## [2026-07-14] evidence | Review and activate Creator Niches collection

- Recovered source metadata for 13 Evidence records in `🧑‍🎨 Power to Creators → ⚡️ Niches`, preserving three unresolved dates and one unresolved placeholder source rather than inventing provenance.
- Extracted and classified 26 atomic claims and registered entries 348–360; anthology progress reached 290 of 686 entries.

## [2026-07-14] synthesis | Create Creator Niches Wiki map

- Synthesized one Hub, one Signal, three Concepts, one Framework, one Debate, and one Question; promoted no Trend from selected observations and forecasts.
- Separated allocation, infrastructure, and livelihood, and added the Practical creator arc to make runway and protected attention explicit.
- Assessed five inherited propositions and opened two stable propositions on plural taste power laws and agent-mediated niche software.

## [2026-07-14] evidence | Review and activate Creator Vibe collection

- Recovered source metadata for 44 Evidence records in `🧑‍🎨 Power to Creators → 😍 Vibe`, preserving nine unresolved publication dates rather than inventing provenance.
- Extracted and classified 88 atomic claims and registered entries 361–404; anthology progress reached 334 of 686 entries.

## [2026-07-14] synthesis | Create Creator Vibe Wiki map

- Synthesized one Hub, three Signals, three Concepts, one Framework, one Debate, and one Question; expanded the existing Abundance relocates bottlenecks Concept with reciprocal Evidence and relationships.
- Framed Vibe as contextual judgment under cheap production, distinguishing production abundance from taste, trust, responsibility, slowness, and subtraction.
- Promoted no Trend because the collection combines heterogeneous cases, interpretations, prescriptions, and forecasts without comparable repeated observations over time.
- Assessed six inherited propositions and opened two stable propositions on post-automation status and slow, subtractive interfaces.

## [2026-07-14] evidence | Review and activate Creator Gameplay collection

- Recovered source metadata for 94 Evidence records in `🧑‍🎨 Power to Creators → 🕹 Gameplay`, including repair of one malformed placeholder citation; three publication dates remain explicitly unresolved.
- Extracted and classified 188 atomic claims and registered entries 405–498; anthology progress reached 428 of 686 entries.

## [2026-07-14] synthesis | Create Creator Gameplay Wiki map

- Synthesized one Hub, six Signals, five Concepts, two Frameworks, two Debates, and one Question; expanded the Abundance response stack and the apprenticeship Question with reciprocal links and Gameplay Evidence.
- Added the Intent-to-accountability loop and AI agency audit to separate capability access from context, verification, skill formation, hidden work, value capture, responsibility, and recourse.
- Promoted no Trend because dated cases support mechanisms but the strongest directional claims remain selected practitioner accounts or forecasts rather than comparable repeated outcomes.
- Assessed 15 inherited synthesis-backlog propositions and opened three stable propositions on distributed capability, verification capacity, and the future supply of expert judgment.

## [2026-07-14] evidence | Review and activate Futuring collection

- Recovered source metadata for 76 Evidence records in `👩🏻‍🎓 How We Learn → 🔮 Futuring`, preserving 14 unresolved publication dates rather than assigning chronology without evidence.
- Extracted and classified 152 atomic claims and registered entries 499–574; anthology progress reached 504 of 686 entries.

## [2026-07-14] synthesis | Create Futuring Wiki map

- Synthesized one Hub, six Signals, five Concepts, two Frameworks, two Debates, and one Question; expanded the shared-reality Question with a reciprocal relational-AI link.
- Added the Adaptive futuring cycle and Uncertainty-to-action matrix to connect signal curation, present perception, historical mechanism, plural scenarios, reversible probes, anticipatory friction, and revision.
- Promoted no Trend because the collection supplies strong mechanisms and dated cases but no consistently measured directional outcome across time and institutions.
- Assessed five inherited synthesis-backlog propositions and opened three stable propositions on reversible probes, deployment governance, and shared AI surfaces.

## [2026-07-14] evidence | Review and activate Architectures collection

- Recovered source metadata for 50 Evidence records in `👩🏻‍🎓 How We Learn → 🏛 Architectures`, preserving two unresolved and two inferred publication dates rather than inventing precision.
- Extracted and classified 100 atomic claims and registered entries 575–624; anthology progress reached 554 of 686 entries.

## [2026-07-14] synthesis | Create Architectures Wiki map

- Synthesized one Hub, four Signals, six Concepts, one Framework, two Debates, and two Questions; updated 14 existing pages with Architectures Evidence and reciprocal typed links.
- Added the Capability-to-architecture loop to connect purpose, changing capability, work-system diagnosis, workflow and authority redesign, agent and human interfaces, assurance, and repeated reallocation.
- Strengthened but did not promote the candidate software-work Trend: the collection adds newer practice accounts and counterpressure from architecture and verification, not representative industry measurement.
- Assessed 22 inherited synthesis-backlog propositions and opened three stable propositions on capability-centered redesign, architecture and assurance under abundant generation, and agent-compatible infrastructure with human recourse.

## [2026-07-14] evidence | Review and activate Sustaining collection

- Recovered source metadata for 36 Evidence records in `👩🏻‍🎓 How We Learn → ☯️ Sustaining`, preserving seven unresolved and one inferred publication dates rather than inventing chronology.
- Extracted and classified 72 atomic claims and registered entries 625–660; anthology progress reached 590 of 686 entries.

## [2026-07-14] synthesis | Create Sustaining Wiki map

- Synthesized one Hub, four Signals, six Concepts, one Framework, two Debates, and two Questions; updated eight existing pages with Sustaining Evidence and reciprocal typed links.
- Added the Sustaining capacity loop to connect variation, selection, diffusion, context ownership, human-capacity renewal, reinvestment, and movement to the next S-curve.
- Promoted no Trend because the strongest claims about renewal, capacity erosion, betterment, and ecosystem competition remain mechanisms, interpretations, or forecasts rather than comparable repeated outcomes.
- Assessed 20 inherited synthesis-backlog propositions and opened three stable propositions on renewal capacity, delayed human-capacity loss, and owned testable context at machine speed.

## [2026-07-14] evidence | Review and activate Transitions collection

- Recovered source metadata for 26 Evidence records in `👩🏻‍🎓 How We Learn → 💥 Transitions`, preserving unresolved and partial fields rather than inventing provenance.
- Extracted and classified 52 atomic claims and registered entries 661–686.
- Repaired an earlier manifest bookkeeping omission by registering the already reviewed 70-record `🔮 After the Internet → 👯 Culture` collection; no Evidence or claim content changed.
- Completed anthology coverage at 686 of 686 entries across all 16 collections.

## [2026-07-14] synthesis | Create Transitions Wiki map

- Synthesized one Hub, four Signals, six Concepts, one Framework, two Debates, and two Questions; updated six existing pages with Transitions Evidence and reciprocal typed links.
- Added the Transition integration stack to connect human outcomes, technical ingredients, task-boundary work, institutional pace layers, epistemic fluency, cultural legitimacy, and continuing activity–alignment monitoring.
- Promoted no Trend because the collection supplies mechanisms, interpretations, and isolated cases rather than comparable repeated directional outcomes.
- Assessed all 17 inherited synthesis-backlog propositions and opened three stable propositions on multi-layer transition integration, resistance as legitimacy evidence, and replacement signals after cheap implementation.

## [2026-07-20] reconciliation | Review mature synthesis propositions

- Reviewed all 21 `strengthened` or `qualified` synthesis-backlog propositions for reader value, Evidence character, overlap, related Wiki objects, and Trend readiness.
- Recommended publishing 19 as distinct Wiki Propositions and retaining two qualified records internally until their confounded or weakly observed claims can be resolved.
- Recommended no direct Trend promotions: the current top-level Evidence lists contain only nine observations among 111 cited claims, and no proposition adds the required repeated directional cases.
- Recorded the report in `system/reviews/proposition-reconciliation.md`; changed no Wiki pages, backlog records, schema rules, indexes, or proposition statuses.

## [2026-07-20] synthesis | Publish reader-facing Propositions

- Added Propositions as a first-class Wiki type with schema, template, validator fixture, deterministic index support, and steady-state maintenance rules.
- Published 19 strengthened or genuinely qualified Proposition pages while preserving their original `prp-` identities; reconstructed their cumulative Evidence arrays with stable claim anchors from later collection assessments.
- Marked the corresponding backlog records `promoted` with exact resolution targets and reclassified the two misleadingly qualified internal records as `open` while preserving their assessment histories.
- Connected Propositions to relevant Hubs, Signals, Concepts, Frameworks, Debates, Questions, and the existing Trend, using reciprocal typed relationships where the ontology supports them.
- Kept Trend distinct: no Proposition was promoted directly because the corpus still lacks the repeated dated directional observations required by the Trend rule.

## [2026-07-20] reconciliation | Return Propositions to private synthesis memory

- Reversed the reader-facing Proposition trial after editorial review found that the pages read as process-heavy analytical records rather than durable Wiki entries.
- Removed the 19 Proposition pages, public type and template, index section, Hub navigation, and reciprocal typed links without changing Signals, Concepts, Frameworks, Trends, Debates, or Questions substantively.
- Returned the 19 backlog records to 14 `strengthened` and 5 genuinely `qualified` states with null resolution targets; retained their expanded exact Evidence anchors, improved wording, stable identities, and assessment histories.
- Kept `prp-e5fc4d5c24c3` and `prp-7650797f1cdc` as `open` because their central relationships remain confounded or insufficiently observed.
- Established Propositions as private synthesis memory assessed during individual-source ingestion and promoted only when they resolve into an established Wiki type.

## [2026-07-22] evidence | Ingest The Future Worth Building Is Human

- Captured and finalized `raw/web/2026-07-22-the-future-worth-building-is-human.md` as `evidence/sources/the-future-worth-building-is-human-evi-d29670f349f2.md` with 6 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 6 Wiki page(s) cite the resulting Evidence.

## [2026-07-22] evidence | Ingest Thinking with LLMs: A Reflection

- Captured and finalized `raw/web/2026-07-22-thinking-with-llms-a-reflection.md` as `evidence/sources/thinking-with-llms-a-reflection-evi-faaa31ee0421.md` with 9 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 8 Wiki page(s) cite the resulting Evidence.

## [2026-07-22] evidence | Ingest X post wrapper for Banning AI in Law School

- Captured and finalized `raw/web/2026-07-22-steven-sinofsky-stevesi-on-x.md` as `evidence/sources/steven-sinofsky-stevesi-on-x-evi-1400cea4f110.md` with 0 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 0 Wiki page(s) cite the resulting Evidence.

## [2026-07-22] evidence | Ingest Banning AI in Law School: We've Seen This Before

- Captured and finalized `raw/web/2026-07-22-banning-ai-in-law-school-weve-seen-this-before.md` as `evidence/sources/banning-ai-in-law-school-weve-seen-this-before-evi-207599420750.md` with 6 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 6 Wiki page(s) cite the resulting Evidence.

## [2026-07-24] evidence | Ingest Earning Judgment

- Captured and finalized `raw/web/2026-07-24-earning-judgment.md` as `evidence/sources/earning-judgment-evi-207760005515.md` with 7 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 8 Wiki page(s) cite the resulting Evidence.

## [2026-07-24] evidence | Ingest The Operating Model Is the Real AI Harness

- Captured and finalized `raw/web/2026-07-24-the-operating-model-is-the-real-ai-harness.md` as `evidence/sources/the-operating-model-is-the-real-ai-harness-evi-47b5a20b1162.md` with 6 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-07-31] evidence | Ingest Shared Compute and Community-Owned AI

- Captured and finalized `raw/web/2026-07-31-shared-compute-and-community-owned-ai.md` as `evidence/sources/shared-compute-and-community-owned-ai-evi-208108815579.md` with 7 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 5 Wiki page(s) cite the resulting Evidence.

## [2026-07-31] evidence | Ingest 0%, 50%, or 200%

- Captured and finalized `raw/web/2026-07-31-0-50-or-200.md` as `evidence/sources/0-50-or-200-evi-704a6910d89c.md` with 6 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 5 Wiki page(s) cite the resulting Evidence.

## [2026-07-31] evidence | Ingest Let It Crash: How to Steer What Comes After

- Captured and finalized `raw/web/2026-07-31-let-it-crash-how-to-steer-what-comes-after.md` as `evidence/sources/let-it-crash-how-to-steer-what-comes-after-evi-46e9cb77dc3d.md` with 11 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 5 Wiki page(s) cite the resulting Evidence.

## [2026-08-10] evidence | Ingest Dan Shipper (@danshipper) on X

- Captured and finalized `raw/web/2026-08-10-dan-shipper-danshipper-on-x.md` as `evidence/sources/dan-shipper-danshipper-on-x-evi-4d6fc0f5e1df.md` with 8 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-08-10] evidence | Ingest What will more intelligence actually do for us?

- Captured and finalized `raw/web/2026-08-10-what-will-more-intelligence-actually-do-for-us.md` as `evidence/sources/what-will-more-intelligence-actually-do-for-us-evi-6d1521adbc8d.md` with 12 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 5 Wiki page(s) cite the resulting Evidence.

## [2026-08-14] evidence | Ingest When the Models Get Better, Your TAM Should Go Up

- Captured and finalized `raw/web/2026-08-14-when-the-models-get-better-your-tam-should-go-up.md` as `evidence/sources/when-the-models-get-better-your-tam-should-go-up-evi-29342fde9096.md` with 13 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-08-14] evidence | Ingest AI Adoption is a Myth

- Captured and finalized `raw/web/2026-08-14-ai-adoption-is-a-myth.md` as `evidence/sources/ai-adoption-is-a-myth-evi-112f1f52da2b.md` with 9 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-08-14] evidence | Ingest To FDE, or not to FDE?

- Captured and finalized `raw/web/2026-08-14-to-fde-or-not-to-fde.md` as `evidence/sources/to-fde-or-not-to-fde-evi-efcf1dd5486b.md` with 10 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-08-24] evidence | Ingest Being wrong is still one of the best mechanisms by which you become less wrong

- Captured and finalized `raw/web/2026-08-24-being-wrong-is-still-one-of-the-best-mechanisms-by-which-you-become-less-wrong.md` as `evidence/sources/being-wrong-is-still-one-of-the-best-mechanisms-by-which-you-become-less-wrong-evi-48605f3d89a8.md` with 6 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-08-24] evidence | Ingest Previously Unmanufacturable

- Captured and finalized `raw/web/2026-08-24-previously-unmanufacturable.md` as `evidence/sources/previously-unmanufacturable-evi-4d49249b45d7.md` with 6 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-08-24] evidence | Ingest What changed: The mental models we carry (Part 2 of 3)

- Captured and finalized `raw/web/2026-08-24-what-changed-the-mental-models-we-carry-part-2-of-3.md` as `evidence/sources/what-changed-the-mental-models-we-carry-part-2-of-3-evi-aca4450c0099.md` with 10 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-08-31] evidence | Ingest The Network Always Beats the Castle

- Captured and finalized `raw/web/2026-08-31-the-network-always-beats-the-castle.md` as `evidence/sources/the-network-always-beats-the-castle-evi-1a4b91886b9a.md` with 13 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-09-06] evidence | Ingest Applied AI Doesn't Work

- Captured and finalized `raw/web/2026-09-06-applied-ai-doesnt-work.md` as `evidence/sources/applied-ai-doesnt-work-evi-f6f3996faaab.md` with 15 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 5 Wiki page(s) cite the resulting Evidence.

## [2026-09-06] evidence | Ingest The Cognitive Revolution (When Machines Do The Thinking)

- Captured and finalized `raw/web/2026-09-06-the-cognitive-revolution-when-machines-do-the-thinking.md` as `evidence/sources/the-cognitive-revolution-when-machines-do-the-thinking-evi-45a1a23ce86b.md` with 20 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-09-12] evidence | Ingest Fire, Ready, Aim

- Captured and finalized `raw/web/2026-09-12-fire-ready-aim.md` as `evidence/sources/fire-ready-aim-evi-070971abc1c7.md` with 13 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-10-09] evidence | Ingest Agents - and their better half

- Captured and finalized `raw/web/2026-10-09-agents-and-their-better-half.md` as `evidence/sources/agents-and-their-better-half-evi-f032128a8cc6.md` with 12 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-10-09] evidence | Ingest The Year AI Came For Us: Teaching Entrepreneurship Will Never Be The Same

- Captured and finalized `raw/web/2026-10-09-steve-blank-the-year-ai-came-for-us-teaching-entrepreneurship-will-never-be-the.md` as `evidence/sources/the-year-ai-came-for-us-evi-15cd0e183003.md` with 18 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 5 Wiki page(s) cite the resulting Evidence.

## [2026-10-09] evidence | Ingest Will AI Replace Workers? Not If We Build It Right.

- Captured and finalized `raw/web/2026-10-09-will-ai-replace-workers-not-if-we-build-it-right.md` as `evidence/sources/will-ai-replace-workers-not-if-we-build-it-right-evi-d97c890f5391.md` with 39 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 5 Wiki page(s) cite the resulting Evidence.

## [2026-10-16] evidence | Ingest 'Ask for what you want' is a key skill for the 21st century

- Captured and finalized `raw/web/2026-10-16-ask-for-what-you-want-is-a-key-skill-for-the-21st-century.md` as `evidence/sources/ask-for-what-you-want-is-a-key-skill-for-the-21st-century-evi-1ec76f5e388c.md` with 26 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 5 Wiki page(s) cite the resulting Evidence.

## [2026-10-16] evidence | Ingest Patrick Collison (@patrickc) on X

- Captured and finalized `raw/web/2026-10-16-patrick-collison-patrickc-on-x.md` as `evidence/sources/patrick-collison-patrickc-on-x-evi-278f30fb5682.md` with 12 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-10-16] evidence | Ingest AI Is Making Systems Thinking More Valuable

- Captured and finalized `raw/web/2026-10-16-ai-is-making-systems-thinking-more-valuable.md` as `evidence/sources/ai-is-making-systems-thinking-more-valuable-evi-d698feaae662.md` with 27 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-10-30] evidence | Ingest Your Job Can Survive AI. Your Salary Might Not.

- Captured and finalized `raw/web/2026-10-30-your-job-can-survive-ai-your-salary-might-not.md` as `evidence/sources/your-job-can-survive-ai-your-salary-might-not-evi-b1033f5ecf33.md` with 20 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-10-30] evidence | Ingest Six Gutenberg Revolutions in a Row

- Captured and finalized `raw/web/2026-10-30-six-gutenberg-revolutions-in-a-row.md` as `evidence/sources/six-gutenberg-revolutions-in-a-row-evi-01ffdeebefe7.md` with 37 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-11-06] evidence | Ingest Cognitive Mercantilism

- Captured and finalized `raw/web/2026-11-06-cognitive-mercantilism.md` as `evidence/sources/cognitive-mercantilism-evi-11f803bdf2d2.md` with 31 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-11-06] evidence | Ingest The Organisation as Software

- Captured and finalized `raw/web/2026-11-06-the-organisation-as-software.md` as `evidence/sources/the-organisation-as-software-evi-ed5cace33a3c.md` with 31 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-11-06] evidence | Ingest ☞ Software Finds Its Natural Size

- Captured and finalized `raw/web/2026-11-06-software-finds-its-natural-size.md` as `evidence/sources/software-finds-its-natural-size-evi-a2e437916796.md` with 16 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-11-20] evidence | Ingest Thorsten Ball (@thorstenball) on X

- Captured and finalized `raw/web/2026-11-20-thorsten-ball-thorstenball-on-x.md` as `evidence/sources/thorsten-ball-thorstenball-on-x-evi-aadd25aa2934.md` with 9 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-11-20] evidence | Ingest Built to Be Bypassed

- Captured and finalized `raw/web/2026-11-20-built-to-be-bypassed.md` as `evidence/sources/built-to-be-bypassed-evi-c25f7c4ac8eb.md` with 30 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-11-20] evidence | Ingest How AI-Native Companies Turn Every Employee into an Intrapreneur

- Captured and finalized `raw/web/2026-11-20-how-ai-native-companies-turn-every-employee-into-an-intrapreneur.md` as `evidence/sources/how-ai-native-companies-turn-every-employee-into-an-intrapreneur-evi-4d699a454374.md` with 35 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-11-27] evidence | Ingest Steve Yegge (@Steve_Yegge) on X

- Captured and finalized `raw/web/2026-11-27-steve-yegge-steve-yegge-on-x.md` as `evidence/sources/steve-yegge-steve-yegge-on-x-evi-85476143fb67.md` with 18 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 2 Wiki page(s) cite the resulting Evidence.

## [2026-11-27] evidence | Ingest Butler agents and gardener agents

- Captured and finalized `raw/web/2026-11-27-nicholas-charriere-on-x-butler-agents-and-gardener-agents-x.md` as `evidence/sources/nicholas-charriere-on-x-butler-agents-and-gardener-agents-x-evi-0f104b32eed7.md` with 19 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-11-27] evidence | Ingest Anthropic Has Found the Real AI Revolution. It's Organisational Change.

- Captured and finalized `raw/web/2026-11-27-anthropic-has-found-the-real-ai-revolution-its-organisational-change.md` as `evidence/sources/anthropic-has-found-the-real-ai-revolution-its-organisational-change-evi-b39bcab48fd7.md` with 23 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-12-05] evidence | Ingest Simon Wardley on human understanding and engineering practice

- Captured and finalized `raw/web/2026-12-05-x-any-thoughts-on-the-recent-outages-me-not-something-ive-looked-into-ive-been-b.md` as `evidence/sources/simon-wardley-on-human-understanding-and-engineering-practice-evi-37ad25f972b7.md` with 15 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.

## [2026-12-11] evidence | Ingest The Organizational AI Gap

- Captured and finalized `raw/web/2026-12-11-the-organizational-ai-gap.md` as `evidence/sources/the-organizational-ai-gap-evi-ee4f4765ef21.md` with 36 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 4 Wiki page(s) cite the resulting Evidence.

## [2026-12-11] evidence | Ingest Sarah Guo on intelligence and complementary constraints

- Captured and finalized `raw/web/2026-12-11-sarah-guo-saranormous-on-x.md` as `evidence/sources/sarah-guo-saranormous-on-x-evi-4f226690cf33.md` with 12 atomic claim(s).
- Assessed the source against the maintained Wiki and private proposition backlog; 3 Wiki page(s) cite the resulting Evidence.
