# Project Zero — Current State

## Current Direction

Resume the manual-first research workflow from Q001 after the previous checkpoint focused on parking Q003 (DEC003). Specify the Hypothesis Design Agent as a reusable contract; do not build agent software or automate research.

Each hypothesis is an independent, first-class `H` artifact. One agent run may propose zero or more independent H artifact drafts. Reuse the generic artifact template. Do not create a Hypothesis Set artifact, set schema, or hypothesis-specific template.

## Current Objective

Review the third manual AC002 trial's response-only H002 process-hypothesis proposal and its unresolved confidence requirement. AC002 v1.2 and Q001 v1.2 are recorded in the repository indexes. No H artifact has been persisted or approved; human approval remains required before persistence or lifecycle promotion.

## NEXT ACTION

Have the human owner review the response-only H002 process-hypothesis proposal, including its unassigned confidence and unreserved identity, and decide whether it should be revised, declined, or completed for possible persistence. Do not persist or promote it without explicit human approval. Separately, before proposing trading-behavior hypotheses, resolve Q001's operational definition of conditional mean reversion and the undefined “stable enough to justify formulating a testable hypothesis” criterion. The multiple-draft AC002 path remains untested. No software or validator is authorized.

## Why This Matters

Project Zero aims to establish a repeatable process for discovering, validating, deploying, monitoring, and retiring trading edges. A clear contract can make the transition from a Question to independently identifiable, traceable hypothesis proposals inspectable while retaining human control.

Hypothesis formulation must preserve uncertainty: a testable claim is not an established finding, an explanatory conjecture is not automatically a testable hypothesis, and a downstream research question remains distinct. The first and second Q001 trials produced zero proposals; the third produced one response-only process H proposal and no trading-behavior H. This does not establish overall AC002 reliability or general process repeatability; the multiple-draft path remains untested. No H artifact or relationship change has been persisted, and no software or validator was introduced.

## Blockers

- Q001 still lacks an operational definition of conditional mean reversion and a defined “stable enough to justify formulating a testable hypothesis” criterion.
- The proposed H002 confidence cannot be assigned from the repository's undefined confidence convention; its G001 confidence requirement remains unresolved. H002 is not persistence-ready and its ID is not reserved.
- AC002's multiple-draft path remains untested. No H artifact has been persisted or approved; no software or validator is authorized.

## Last Session

- The prior committed checkpoint followed DEC003's decision to park Q003 and directed selection of a new question. The current direction explicitly resumes the Q001 hypothesis-design workflow instead.
- AC001 v1.2 and AC002 v1.2 now direct independent runs to use current repository state rather than prior chat or stale summaries. Existing PR001, G002, RG006, DEC001, and RG001 already govern source-of-truth, durable rules, and manual-first boundaries; GUIDE.md and START-HERE.md already provide reusable repository workflow guidance.
- Three manual, read-only trials against Q001 are complete: trial one used AC002 v1.0 and returned zero H drafts; trial two used v1.1 and returned zero; trial three used v1.1 against Q001 v1.2 and proposed one response-only H002 process draft.
- The third trial did not propose a trading-behavior H because the operational definition and prerequisite “stable enough” criterion remain unresolved. It did not change Q001, create H Artifacts, or modify relationships. The proposed H002 identity is unreserved; confidence is unassigned because no scale or calibration is defined.
- H002 is not persistence-ready or approved. The third trial exercised the one-draft path; the multiple-draft path remains untested. No artifact relationships were changed, and no software or validator was introduced.
- The manual-first return follows an earlier attempt with Cline and autonomous agents that did not produce satisfactory results.

## EXIT CHECK

This objective is complete when:

- [x] Existing methodology, artifact, and agent-contract conventions have been reviewed.
- [x] AC002 is drafted using existing agent-contract conventions and the approved independent-H architecture.
- [x] Three manual, read-only AC002 trials against Q001 are complete; they returned zero, zero, and one response-only H proposal.
- [x] The third trial produced a case-specific process H002 proposal; no H artifact or relationship was persisted or modified.
- [x] Repository indexes and embedded AC001/AC002 prompts now reflect current versions and repository-grounded execution context.
- [ ] Human review the H002 proposal and resolve its confidence requirement before deciding whether to persist it.
- [ ] Resolve Q001's market-behavior operational definition and prerequisite criterion before proposing trading-behavior hypotheses.
- [ ] Trial AC002's multiple-draft path in a future suitable case; AC002 is not fully validated.
- [ ] A human reviews and explicitly approves any proposed H artifact before persistence or lifecycle promotion.
- [x] No Hypothesis Set artifact, set schema, or hypothesis-specific template is introduced.
- [x] No software implementation or automated validator is authorized.
