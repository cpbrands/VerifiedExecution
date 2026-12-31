---
id: CONFORMANCE
title: Verified Execution Conformance Specification
version: "0.3-draft.1"
status: Draft
document_type: Standard
category: Conformance
author: Verified Execution Editorial Board
created: null
updated: 2026-12-30
depends_on:
  - VE-000
  - VE-001
  - VE-002
  - VE-003
  - VE-004
  - VE-005
  - VE-006
related_documents:
  - RS-INDEX
  - RFC-015
  - ADR-015
  - RFC-015-COMPATIBILITY
recovery_note: Original creation date not established from the document.
supersedes: null
superseded_by: null
---

# Verified Execution Conformance Specification

> **Draft revision notice (non-normative).** Version 0.3-draft.1 is allocated; publication, integration and effective applicability are distinct from the recorded adoption of the §5.3 wording. This Draft establishes no effective date, selected edition, supersession, migration or implementation conformance. The 0.2 Draft and every earlier claim retain their original terms. Both supersession fields are null; the historical metadata remains intact in the immutable original.

## 1. Status

This document is Draft. No implementation may claim complete VE conformance until every mandatory dependency and mandatory protocol profile it uses is Approved and accompanied by normative test vectors.

`KERNEL_VALIDATION.md`, pressure tests, and reference scenarios are evidence inputs, not normative dependencies.

## 2. Conformance principle

VE standardizes observable semantic and protocol behavior, not programming language, storage system, operating system, deployment topology, or cloud provider.

Equivalent implementation is not required. Equivalent accepted inputs, decisions, lifecycle projections, evidence bindings, and failure behavior are required within the claimed profile.

## 3. Conformance claim

A conformance claim MUST identify:

- each specification identifier and version;
- each canonical representation profile;
- each Rule profile;
- each verification/signature profile;
- supported object and scenario profiles;
- any permitted implementation limits;
- the exact conformance-vector release passed.

An implementation MUST NOT claim conformance to an incomplete profile.

## 4. Core requirements

A conforming implementation, within its claimed scope, MUST:

1. preserve Action immutability and two-layer identity requirements;
2. reject non-canonical or out-of-profile representations before authoritative use;
3. preserve Event immutability and append-only history;
4. derive Lifecycle state exclusively from authoritative ordered Events;
5. prevent an Adapter from creating semantic authorization;
6. mediate every claimed protected effect through an Execution Boundary;
7. preserve the distinction among authorization, execution attempt, authoritative commit, uncertainty, and Receipt;
8. fail closed when required authority, verification, Rule inputs, or profile support is absent;
9. prevent a candidate object from authorizing the authority required to trust itself;
10. produce sufficient evidence to reproduce the claimed semantic result.

## 5. Conformance classes

### 5.1 Representation conformance

Parses and validates the claimed canonical profile, including canonicality, resource bounds, object schema, and digest computation. This class is unavailable until the corresponding profile is Approved.

### 5.2 Semantic replay conformance

Validates Actions and Events, replays Lifecycle rules, and derives Receipts without performing external execution.

### 5.3 Execution Boundary conformance

Adds protected execution mediation, Adapter invocation, authoritative Event production, and outcome handling.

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

### 5.4 Governance conformance

Adds Claim verification and deterministic Rule evaluation using declared profiles. It does not make VE an identity provider or policy authority.

### 5.5 Independent verification conformance

Adds portable Digest References, Signature Records, verification-material references, and applicable commit-evidence verification after those mechanisms are Approved.

## 6. Reference scenarios

Only scenarios marked **Normative** in `reference-scenarios/README.md` are mandatory conformance vectors. Placeholder, Draft, Substantive, and Validated scenarios do not become normative merely by existing.

## 7. Failure semantics

Unsupported profile, invalid canonical encoding, failed verification, missing required input, Rule evaluation error, uncertain external outcome, and invalid Event transition MUST remain distinguishable. None may be silently converted into authorization or success.

## 8. Technology independence

Conformance MUST NOT depend on a particular language, database, message bus, model provider, cloud provider, identity provider, or signature envelope unless the conformance claim explicitly names that optional profile.

## Revision history (non-normative)

- **Historical Draft 1.0:** [Original body at creation commit](https://github.com/cpbrands/VerifiedExecution/blob/9563adc5da93bc1de0fbebecd07e4d8a527df4b7/CONFORMANCE.md), SHA-256 `7ee5c082839f8fef48dc7ed5beac8b47d9c9f3e717d83d4843b658fbe3527368`. The historical 0.1 reference in the later 0.2 metadata does not establish a separately recoverable edition. Do not infer a continuous version lineage.
- **0.2 (Draft):** [Exact baseline body](https://github.com/cpbrands/VerifiedExecution/blob/370d9192875a71f6e0822697d5abdf428ed5434c/CONFORMANCE.md), SHA-256 `4184aa981d02c0959abceed95ace1561d7f219299c32fb2691396ef4861c2133`. Retains original metadata and clauses. Earlier claims continue to resolve under their actual original governing versions, not the latest path.
- **0.3-draft.1 (Draft; allocated 2026-12-30):** Class B revision inserts the separately declared continued-execution interchangeability subsection under 5.3. The design accepted under [RFC-015](rfcs/RFC-015-continued-execution-interchangeability.md) and [ADR-015](adrs/ADR-015-continued-execution-interchangeability.md) was adopted for this prospective version only. The prospective assessment duty and claim-specific obligations apply only if the new regime is later authorized and applicable. Prior claims keep their original terms. No effective date is assigned; the existing seven-premise VE-006 §18 remains unchanged.
