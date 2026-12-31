---
id: "ADR-015"
title: "Keeping history substitution separate from baseline determinism"
version: "0.1"
status: Accepted
document_type: "Architectural Decision Record"
category: "Architecture"
author: "Verified Execution private governance preparation"
created: 2026-12-30
updated: 2026-12-30
depends_on:
  - SPECIFICATION-GOVERNANCE
  - CONFORMANCE
  - VE-006
related_documents:
  - RFC-015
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

# ADR-015 · Keeping history substitution separate from baseline determinism

| Field | Record |
|---|---|
| Identifier | `ADR-015` · allocated |
| Status | Accepted for the recorded design |
| Date | 30 December 2026 · private design acceptance; effective date unassigned |
| Related RFC | [RFC-015](../rfcs/RFC-015-continued-execution-interchangeability.md) · Assessing continued-execution interchangeability |
| Adopted text SHA-256 | `d59b58e79dcd8be1ff82028806549d45ee31ea7e213672599b137d894bcdfe4e` |

## Context

A producer can restore an intact authoritative stream without offering to continue from a different history. Where the producer does offer substitution, a common state or successful replay can conceal a lost lawful operation. Separately, identical observations may leave the true external effect uncertain. An assessment that omits this distinction can mislead a person deciding whether a retry is safe.

## Decision

**Accepted for the recorded design.** Place the exact candidate in separately versioned CONFORMANCE 0.3-draft.1 §5.3 (Draft, no effective applicability assigned). Retain VE-006’s ownership of execution semantics and the independent seven-premise duty. Apply the following separation of responsibilities.

1. Each applicable §18 or interchangeability assessment under that revision accounts for material differences beyond the seven premises, their evidence and any unresolved consequences. This duty applies to the assessor even when no producer offers substitution.
2. A producer’s actual assertion triggers a separate declaration and a demonstration across every finite continuation in the promised scope. Material history, corresponding lawful choices, decisions, evidence obligations and failure distinctions survive each match in both directions. Omitting the declaration does not avoid the duty.
3. A new assessment keeps each governing contract and original subject binding intact. A promised recovery variation cannot be discarded because it changes the available proof. Equivalence confers no authority to invoke, retry, rewrite history or transfer proof.

The approved classification covers this prospective extension only. Earlier claims, assessment purposes and valid behaviors retain their original terms. Refer any conflicting entitlement or loss of conformance for Class C assessment. No automatic migration, translation or new profile selection is implied.

## Alternatives

Equal-state comparison loses future choices. A universal substitution obligation would burden ordinary Boundaries. A shared disclosure rule plus a claim-specific continuation test targets both concerns while keeping §18 unchanged. Requiring literal identity of every immaterial diagnostic link would exceed the materiality criterion. Each original link still remains intact.

## Consequences

Assessors must distinguish a declaration defect, an established counterexample, missing support and the independent baseline finding. Evidence may be reusable for a new assessment with supplementation. The original record remains historically assessable. A proof covering every continuation can be costly. A producer may limit its promise in advance where the governing rules justify that scope. A test sample cannot stand in for coverage.

The design requires no new primitive, execution right, algorithm, deadline or guarantee of convergence. It cannot settle unknown external facts or supply missing owner rules. The private design acceptance date is 30 December 2026; no implementing release or effective date has been set.

## Affected Specifications

CONFORMANCE §5.3 is the sole proposed clause change. VE-006 §§18 and 24, VE-000 §§27–28, VE-002, VE-003, VE-004, VE-005, the Event Semantic Field Contract and ADR-011 §4.1 retain their scopes and status. Neither the separate Event A/B decision nor PR #106 determines this proposal’s activation.

## Related RFC

The companion [RFC-015](../rfcs/RFC-015-continued-execution-interchangeability.md) contains the exact candidate, options and architectural tests. If a future revision changes that text or its scope, reconcile it with the Founder’s decision before relying on the classification. The Founder accepted the design, adopted the exact clause prospectively and allocated RFC-015, ADR-015 and CONFORMANCE 0.3-draft.1 Draft. Original reviewed ADR SHA-256 `250f220938408e576493db094568eb10adeb9a23e28eae0ea486226fd8fa3e2a`. Retained acceptance, adoption and allocation record identities are given in RFC-015. See [compatibility](../rfcs/support/RFC-015-compatibility.md) and [invariants](../rfcs/support/RFC-015-invariants.md). No effective applicability, mature specification, integration, source selection or implementation conformance follows.
