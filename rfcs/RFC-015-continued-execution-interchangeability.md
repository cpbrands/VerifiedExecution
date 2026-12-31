---
id: "RFC-015"
title: "Assessing continued-execution interchangeability"
version: "0.1"
status: Accepted
document_type: "RFC"
category: "Architecture"
author: "Verified Execution private governance preparation"
created: 2026-12-30
updated: 2026-12-30
depends_on:
  - SPECIFICATION-GOVERNANCE
  - CONFORMANCE
  - VE-006
related_documents:
  - ADR-015
  - RFC-015-COMPATIBILITY
  - RFC-015-INVARIANTS
  - RFC-015-CHANGELOG-ENTRY
  - ADR-011
  - VE-000
  - VE-002
  - VE-003
  - VE-004
  - VE-005
  - EVENT-SEMANTIC-FIELD-CONTRACT
supersedes: null
superseded_by: null
---

# RFC-015 · Assessing continued-execution interchangeability

**Identifier** — `RFC-015` · **Status** — Accepted for the recorded design · **Prepared and accepted** — 30 December 2026

**Companion** — [ADR-015](../adrs/ADR-015-continued-execution-interchangeability.md), Accepted for the recorded design. Supporting references: [compatibility](support/RFC-015-compatibility.md), [invariants](support/RFC-015-invariants.md), [proposed changelog](support/RFC-015-changelog-entry.md). Their derived document keys are informative, not additional numbered RFC/ADR allocations.

## Context

A history prefix is the authoritative sequence of Events through a chosen point. Restoring that same sequence after a crash is ordinary recovery. A producer makes a stronger promise if it says a different prefix can take over and leave the same lawful choices available. Two histories can agree on the current Lifecycle state and disagree on the next decision that can lawfully be recorded.

VE-006 §18 assigns the Execution Boundary a determinism obligation. The seven premises are Action, Lifecycle version, identity context, delegation context, policy decisions, approval decisions and Adapter observations. The clause does not prescribe a complete test for a producer’s separate substitution promise. CONFORMANCE §§2–4 already require observable semantic behavior and reproducible evidence within the claimed profile. Section 5.3 is the existing place to declare the additional capability.

## Motivation

Suppose two otherwise comparable histories can both record successful validation. In one, that append uses the last legal sequence value. In the other, room remains to record an otherwise lawful authorization. Both reach READY. A replacement that loses that next operation breaks a promise covering both steps.

A second problem exists without any substitution promise. An unreplied invocation may have settled, while another run never dispatched. Delivered Adapter observations can be identical. An assessor needs to expose the effect difference or the limits of the evidence while still assessing §18 on its seven premises. Agreement on history alone cannot authorize a second debit.

## Proposed Change

In the allocated prospective Draft CONFORMANCE 0.3-draft.1, insert the following exact text after the existing sentence in §5.3 and before §5.4. Keep every other requirement in force. The candidate is UTF-8 with LF endings, including the final LF, and contains 5,367 bytes. Its SHA-256 is `d59b58e79dcd8be1ff82028806549d45ee31ea7e213672599b137d894bcdfe4e`. The excerpt alone is the adopted new specification clause; its application is prospective and no effective date is assigned. The headings and analysis surrounding it have no normative effect.

### Exact candidate for insertion

#### Continued-execution interchangeability

**Applicability.** Execution Boundary conformance alone does not require this capability. Whenever a producer asserts under this revision that one authoritative Event history prefix can stand in place of another for continued execution, the producer MUST declare the capability separately and satisfy this subsection. The substance of the assertion controls, regardless of label or omission of the declaration. Replay, recovery of the same authoritative stream, and replacement of a component alone do not assert substitution. Earlier claims MUST be assessed under their original versions, scope and terms. Reusing an earlier label for an assertion under this revision does not exempt that assertion.

**Independent duty.** Every Execution Boundary remains subject to VE-006 §18. Its seven-premise determinism obligation MUST be assessed independently of this claim. In each §18 or interchangeability assessment under this revision, the assessor MUST identify material differences outside those premises, their evidentiary basis and their effect, including any unresolved effect. Such differences neither add prerequisites to §18 nor excuse noncompliance.

**Scope.** In addition to §3, the producer MUST specify before comparison the prefixes or families covered, Actions, applicable contracts and authorities, comparison and recovery points, governed operations and requests, material observations, evidence and failure distinctions, and supported variations in delivery, verification and interruption. The declaration MUST identify who determines evidence membership, verification finality and outstanding attempts. The scope MUST cover the full promise. Limits and exclusions MUST be justified by that promise and governing rules. The producer MUST NOT use an empty scope, exclude a case because it fails, or condition coverage on both prefixes already permitting the operation.

**Historical facts.** For every covered pair, the producer MUST establish both prefixes independently and show a consistent correspondence preserving material historical facts, including order, causal relationships, authority, evidence bindings, required explanations, attempts and outcomes. A difference is material if it changes a fact or explanation required by the governing rules or promise, or can affect a covered operation, decision, evidence obligation or failure distinction. Each original occurrence and its recorded references MUST be preserved intact. Across alternatives, the correspondence MUST preserve distinct occurrences and every material reference relationship. Within one stream, exact occurrence identity and authoritative membership MUST be preserved. Across alternatives, each binding MUST remain with its actual subject. Correspondence cannot rewrite history or transfer proof.

**Continued execution.** The producer MUST show that the correspondence holds initially and throughout every finite continuation in scope. For every reachable corresponding pair and every in-scope variation under the governing contracts independently applicable to each side and the corresponding external conditions fixed by the declared scope, the producer MUST:

1. Identify every in-scope request and every in-scope operation lawful on either side independently of whether a candidate can be constructed on both sides. Evaluate identifier, sequence and proof requirements separately on each side.
2. For each permitted material response or outcome on either side, show a permitted counterpart on the other for the corresponding request, operation or external development. The match MUST preserve lawful choices, decisions, evidence obligations, refusals and material failure distinctions, including those in §7.
3. Show that each such match extends the same correspondence and preserves these requirements for the resulting pair, including changes in outstanding attempts or evidence without an Event append.

A difference produced by a covered step or included in a promised variation MUST be assessed and MUST NOT be used to exclude the comparison.

The comparison concerns lawful possibilities. It grants no guarantee of eventual progress or completion. The producer MUST account for evidence membership, verification status, late reports and interrupted attempts under the applicable owner rules. An unfinished check MUST NOT be treated as an owner determination.

**Evidence and assessment.** The producer MUST provide reproducible evidence covering the initial correspondence and preservation at every reachable step in both directions. A sample alone cannot establish universal coverage. An exhaustive argument for a bounded scope MUST justify the bound and coverage. An established difference in material historical facts within scope defeats the claim, as does an in-scope step or outcome permitted on one side with no lawful match on the other. Otherwise, a gap in required evidence, authority or coverage leaves it unproved. The assessment MUST distinguish declaration compliance, support for the capability and the independent §18 result.

**Execution authority.** Interchangeability supplies no authority to execute or retry. Before further invocation, the Execution Boundary MUST independently establish the applicable authority and satisfy all governing attempt reconciliation and retry-safety requirements.

### End of candidate

The status of historical CONFORMANCE 0.2 remains Draft. The separately allocated 0.3-draft.1 remains Draft, without an effective date or selected applicability. “v2” identifies the historical wording iteration, not a specification version.

## Alternatives Considered

| Alternative | Assessment |
|---|---|
| Rely on replay or equal current state | Cannot distinguish exhausted capacity, lost future choices or materially different terminal causes. |
| Treat identical post-recovery evidence as a prerequisite | Can exclude the proof loss the producer promised to withstand. |
| Extend §18 to require substitution from every Boundary | Expands a distinct promise to ordinary execution and creates unnecessary compatibility risk. |
| Define the obligation separately for every failover technology | Duplicates the meaning of the promise and makes assessment depend on labels. |
| Retain the existing scope and add the proposed declaration | Keeps the seven-premise test intact. The new regime requires disclosure in every applicable assessment and applies the additional proof burden to the capability when asserted. |

## Architectural Decision Test

| Governance §7 question | Answer |
|---|---|
| Founding Principles | Evidence supports each conclusion. History stays immutable, execution authority stays at the Boundary and decisions remain explainable. See Principles 2–5, 7, 9 and 11–13. |
| Primitive burden | None. The proposal relates existing Events, operations and evidence for a conformance claim. No new right, state, actor with execution authority or protocol object is introduced. |
| Removability | VE can mediate execution without offering substitution. Removing the clause would lose a common assessment for that promise. This supports placement within conformance. |
| Twenty-year relevance | Order, evidence, decisions and consequences remain meaningful across changes in storage, transport, vendors and recovery mechanisms. |
| Independent implementation | Two teams can test the same covered request from either side and compare the remaining choices. A positive result still needs complete applicable owner rules and an argument covering the declared scope. No independent implementation result is claimed. |
| Total conceptual complexity | One criterion replaces separate interpretations of migration, standby and recovery promises. The same report can distinguish applicability, proof and baseline results. It adds assessment work but avoids a new execution mechanism or separate rules per deployment. |

## Compatibility Classification

**Founder-approved Class B, conditional on prospective, separately versioned use of the exact text.** Both the assessor disclosure and the additional producer obligations are included. Earlier claims and bindings keep their original treatment. Section 3 of the compatibility documentation explains when an earlier report may need supplementation for a new assessment. Any loss of prior meaning or conforming behavior suspends reliance on this classification for the conflicting change and returns to the Founder for Class C assessment.

## Security Impact

The test exposes attempts to omit a failed branch, change a reference target, reuse proof for another subject or hide an unobserved effect behind a matching history. An assessor’s declaration cannot establish external facts. The execution domain retains responsibility for correlation, reconciliation and retry safety. Sensitive evidence remains subject to its governing access controls. If access prevents establishing a required fact, record the gap. The proposal creates no access grant.

## Complexity Impact

The principal cost is retaining evidence and demonstrating preservation across branches, including changes without an append. A small finite scope may permit exhaustive analysis. An unrestricted scope requires a general preservation argument. An arbitrary testing cutoff cannot support a broader promise. The text prescribes no proof engine, storage architecture, ordinal allocation policy or distributed coordination protocol.

## Specification Impact

Only CONFORMANCE §5.3 is targeted for new clause text. VE-006 §18, Event identity and ordering, Lifecycle legality, Adapter responsibilities and Execution Right semantics remain unchanged. No source or representation profile is selected. If authorized later, Governance §§9–13 require the RFC decision, ADR record, separate version increment, references, revision history, changelog and applicable conformance-test updates. The proposed changelog entry is held separately.

## Implementation Impact

Assessors need to identify the applicable revision, any substitution assertion, material outside-premise differences and evidence limits. Producers offering the capability need a justified scope and reproducible initial and step evidence. A self-assessing producer carries both responsibilities. Existing records stay intact. The compatibility examples are review aids. They create no required file format, new normative vectors or prescribed implementation order.

## Open Questions

1. The version 0.3-draft.1 and references RFC-015/ADR-015 are allocated. Which effective date and application scope will be separately authorized?
2. Does an applicable external promise protect unqualified reuse of prior reports or a weaker form of substitution? A concrete conflict requires Founder disposition.
3. Which future conformance checks can be made machine-testable for each supported scope? The supplied reasoning examples do not resolve profile-specific intake, verification or external-finality rules.

## Decision

**Accepted for the recorded design on 30 December 2026.** The Founder separately accepted the exact reviewed RFC and companion ADR, adopted the exact clause within the approved prospective Class B scope, and allocated RFC-015, ADR-015 and CONFORMANCE 0.3-draft.1 Draft. The original reviewed RFC remains frozen (SHA-256 `469cc2eee452962626f67015ca98a50d2c85916df5ee527021819ad10e8b31a0`). The acceptance record SHA-256 is `743aed0ee975b7626b43de1a372601ce8773cbfc3ccc60104d49144f265d4213`; adoption record SHA-256 `cddf8690c3cf3a6d8af96089cdac4389755d21dc88047c7a32a76b34274c9c7c`; allocation record SHA-256 `4f3a0581862b5c6d7e1f9e441d2375b5c73edc1168d0c44621a14f6537fc5625`. These retained records are not public attachments. Adoption and allocation do not establish maturity, enactment, publication, integration, source selection or implementation conformance.
