---
id: "RFC-015-INVARIANTS"
title: "Invariant analysis and review cases"
version: "0.1"
status: Draft
document_type: "Invariant Analysis"
category: "Governance"
author: "Verified Execution private governance preparation"
created: 2026-12-30
updated: 2026-12-30
depends_on:
  - SPECIFICATION-GOVERNANCE
  - CONFORMANCE
  - VE-006
related_documents:
  - RFC-015
  - ADR-015
  - RFC-015-COMPATIBILITY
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

# Invariant analysis and review cases

**Non-normative supporting analysis · 30 December 2026**

**Candidate** — CONFORMANCE §5.3, SHA-256 `d59b58e79dcd8be1ff82028806549d45ee31ea7e213672599b137d894bcdfe4e`

## Invariant dispositions

Governance §15 distinguishes preservation, refinement, replacement and removal. The following refinements concern conformance assessment and the scope of a declared promise. They do not elevate a new primitive, axiom or universal substitution duty. Line numbers refer to the standalone 23-line candidate.

| Subject and governing source | Disposition | Consequence and decisive check |
|---|---|---|
| VE-006 §18 and §24 EXB-C10 | Preserved | Line 5 retains identical Action, Lifecycle version, identity context, delegation context, policy decisions, approval decisions and Adapter observations. No eighth premise and no waiver. |
| Evidence and explanation under CONFORMANCE §§2–4 and Founding Principles 3 and 11 | Refined for prospective assessment | Lines 5 and 21 require disclosure of material outside-premise differences for every applicable assessment. Assess baseline, declaration and capability separately. Self-assessment also carries the assessor duty. |
| Scope of observable equivalence under CONFORMANCE §§2–5 | Refined for the asserted capability | Lines 3, 7 and 11–21 require preservation through each finite continuation in the promised scope. The claim includes covered refusals, evidence duties, later choices and material failure reasons. |
| VE-002 §5 and §§21–22, Event field contract §§8 and 12 where applicable | Preserved | Lines 9 and 15 preserve actual records, references, order and subject bindings. Competing unresolved heads do not become valid alternatives. No renumbering or proof transfer. |
| VE-003 §19 and VE-004 Receipt derivation | Preserved | Replay uses authoritative order and applicable versions. Matching state or Receipts cannot erase a material historical cause. |
| VE-005 §11 and VE-006 §§5–6 | Preserved | Replacing an Adapter by itself creates no substitution promise. Assessment cannot delegate authority to the Adapter or bypass protected mediation. |
| VE-003 §§26–27 and ADR-011 §4.1 | Preserved | Lines 19 and 23 keep uncertainty, authority and safe retry separate. A surviving right supplies no proof that another attempt is safe. |
| CONFORMANCE §§1, 3, 6–8 and VE-000 §§27–28 | Preserved | Prior version and maturity gates, failure distinctions and implementation independence survive. No new canonical encoding, proof format, reservation or scheduler. |

**Replaced or removed invariants — none.** Any contrary effect goes back for Class C assessment.

## How to challenge a positive claim

Establish the starting facts, including material terminal causes even when no future transition remains. Begin before a covered interruption. At each reachable pair, examine requests from both sides before requiring a candidate identifier or proof. For every allowed material result, find a corresponding result that preserves the earlier occurrence mapping and leaves the resulting pair able to satisfy the same test. A change to pending evidence or an attempt can matter without any append. The initial case and a repeatable step establish all finite lengths. Exhaustive review is sufficient only for a justified bound with complete coverage.

## Non-normative review cases

These are conditional reasoning checks for later test design. No semantic test was executed. They confer no profile selection, conformance status or vector authority.

| Case | Assumptions | Expected reasoning |
|---|---|---|
| Ordinary Boundary | All seven premises equal. Independent records show no dispatch versus settlement before a lost reply. No substitution promise. | Disclose the material effect in the §18 assessment, assess §18 separately and reconcile before any further invocation. If settlement is unknown, report the limit. |
| Same-stream restart | Acknowledgement lost after a valid append. | Establish membership at the actual head. No second occurrence or automatic substitution claim. |
| Omitted declaration | A producer advertises standby takeover from a different history. | Apply the criterion regardless of name. Record declaration failure separately from the capability evidence. |
| Second append | Under the applicable ordinal rule let U be the unsigned 64-bit maximum. VALIDATING prefixes end at U−2 and U−1. Next consecutive values can be selected and both validly record success. Direct authorization is otherwise lawful with no mandatory approval path. | Both reach READY. Only the first can still append authorization. That unmatched choice defeats a two-step promise, in either comparison direction. No universal contiguous allocation or reserve follows. |
| Branching after a match | One response preserves choices X and Y. Every counterpart preserves only X or only Y. | Individual traces can be matched with hindsight. No single first match preserves both future choices. The claim fails. |
| Interrupted verification | Covered interruption irreversibly destroys the sole admissible proof on one side. The other retains a lawful append. | Compare the loss from the preceding pair. It defeats the promise even without an intervening append. Mere delay or a missing file in the assessor’s copy cannot prove that loss. |
| Cross-edition evidence | Actual, independently supported contracts differ by one mandatory proof for a covered request. | Same final success cannot cure the lost equivalence of evidence obligations. If the operation mapping lacks authority, leave support unproved. |
| Reference consistency | A permitted optional trace link is immaterial throughout the promise. Alternatively a later approval depends on it. | Preserve both originals. Only the first case can lack a counterpart for that link. A changed required target fails. This example assumes a type that permits the field. |
| Terminal history | Cancellation versus expiry is independently established under a wider applicable Lifecycle scope. | Same lack of future choices cannot erase the distinct past. No precedence rule or Lynx deadline is inferred. |
| Uncertainty and refusal | A worker stops before a verdict, verification is unavailable, or an owner establishes failure. | Preserve each applicable distinction. None becomes permission to invoke or retry. A promised deadline cannot be discarded as scheduling delay. |

## Limits

The proposal supplies no universal intake cutoff, valuation of late evidence, multi-writer protocol or new execution contract. An unresolved owner requirement limits the corresponding conclusion. Machine checks can examine declared limits, record identity, order and bounded transitions under a selected scope. Authority, materiality and general continuation coverage still need justified evidence. No representation codec, reviewer oracle or deployment result determines this analysis.
