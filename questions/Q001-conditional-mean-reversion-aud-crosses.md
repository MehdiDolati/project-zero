---
id: Q001
type: question
title: Conditional Mean Reversion in AUDCAD, AUDNZD, and NZDCAD
status: draft
version: 1.2

owner: Project Zero

created: 2026-09-27
last-reviewed: 2026-10-28

created-by-type: human + agent
created-by: |
  Original draft: Codex (OpenAI)
  Source input and direction: Mehdi
  Version 1.1 revision: AI assistant using GitHub Copilot in VS Code
  Version 1.2 revision: AI assistant using GitHub Copilot in VS Code
created-by-version: not available
production-tools: ChatGPT, Codex desktop, VS Code, GitHub Copilot, apply_patch; versions not available
created-at: 2026-09-27T23:24:38+03:30
---

# Purpose

Preserve and investigate a reported observation about possible conditional
mean-reverting behavior in AUDCAD, AUDNZD, and NZDCAD. Assess whether evidence
supports identifying a candidate trading opportunity for further strategy
development and empirical evaluation, while using this investigation as a
bounded pilot of Project Zero's research process. Neither a trading edge nor
general process repeatability is presumed.

---

# Context

The researcher reported prior strategy tests using Bollinger Bands and a
Kaufman Efficiency Ratio regime filter. The reported results raised three
connected but distinct concerns: whether evidence supports a potential trading
opportunity, what could explain the behavior, and whether a candidate strategy
can exploit it robustly after trading costs. The investigation also has a
separate research-process objective: to pilot whether Project Zero's process
supports disciplined, traceable opportunity discovery, including rejection of
unsupported opportunities.

This artifact is the first manual use of the Question / Observation template.

---

# Content

## Raw Input

> من قبلا یک بررسی روی سه جفت ارز انجام دادم
> AUDCAD
> AUDNZD
> NZDCAD
> در تایمهای مختلف و با ستینگهای مختلف بولینجر بند به سوددهی رسیدم. البته از رژیم فیلتر kaufman efficienncy ratio هم استفاده کردم.
> بعد نگران این بودم که شاید تو بک تست ستینگهای مختلف دچار اورفیت شده باشم و ایده را رها کردم. مدلها تو سال 2023 تولید شده بودند. اخیرا که چک کردم این مدلها هنوز تا 2026 داشتند کار می کردند.
> به نظرت می تونیم استراتژی های بازگشت به میانگین برای این جفت ارزها بسازیم؟ بدون اینکه دچار اورفیت بشیم و از اون مهم تر یک دلیل منطقی و فاندامنتال پشت ایده مون وجود داشته باشه؟

## Core Observation / Question

AUDCAD, AUDNZD, and NZDCAD may exhibit conditional mean-reverting behavior.
The reported strategy results are promising, but it is unknown whether they
reflect a persistent market behavior or selection and parameter overfitting.

## Context

The initial strategy exploration used Bollinger Bands across multiple
timeframes and settings, with a Kaufman Efficiency Ratio regime filter. The
models were reportedly created in 2023 and rechecked through 2026.

## Existing Evidence

- The researcher reports profitable historical tests across multiple
  timeframes and Bollinger Band settings on the three currency crosses.
- The researcher reports that models created in 2023 still performed when
  rechecked through 2026.

## Evidence Status / Provenance

All items under Existing Evidence are user-reported and unverified. The data
source, strategy specifications, parameter-search space, code or platform
files, transaction-cost assumptions, and original result records have not yet
been preserved as Project Zero artifacts. No registered Evidence artifact
exists for these claims.

## Assumptions / Interpretations

- The reported profitability may reflect conditional mean reversion rather
  than a favorable historical sample or selection bias.
- Performance observed through 2026 may indicate persistence rather than luck,
  leakage, or unrecorded changes to the model or data.
- Economic relationships among Australia, Canada, and New Zealand may provide
  a plausible explanation for the behavior.
- A Bollinger Band and Kaufman Efficiency Ratio implementation may be capable
  of exploiting the behavior after realistic trading costs.

## Unknowns

- The precise entry, exit, sizing, and regime-filter rules.
- The complete parameter-search space and number of tested variants.
- Data provider, price convention, quality controls, and exact in-sample and
  out-of-sample periods.
- Spread, slippage, financing, execution, and liquidity assumptions.
- The statistical definition and regime conditions of mean reversion.
- Whether any observed behavior is stable across timeframes, market regimes,
  and the three individual pairs.
- The proposed economic mechanism and its observable predictions.

## Primary Research Question

For AUDCAD, AUDNZD, and NZDCAD, considered separately where evidence permits,
what evidence, if any, supports identifying a candidate conditional
mean-reversion opportunity worth further strategy development and empirical
evaluation, and what evidence weighs against identifying one?

## Candidate Opportunity Meaning

Here, a candidate opportunity means a possibility judged worth further
strategy development and empirical evaluation. Identifying one does not
establish profitability, robustness, readiness for deployment, or permission
to trade. The evidence and decision criteria for judging whether a candidate
warrants that further work remain unresolved.

## Research-Process Pilot Objective

Use this investigation as a pilot to assess whether Project Zero's research
process supports disciplined, traceable, and repeatable opportunity discovery,
including the ability to reject unsupported opportunities. This process
assessment is related to, but distinct from, whether a candidate trading
opportunity is identified. Finding a promising candidate would not establish
that the research process is repeatable. One investigation can provide
case-specific pilot evidence and reveal process strengths or shortcomings;
it cannot establish general repeatability across research cases. That broader
claim would require evidence from additional cases.

## Pilot Observation Dimensions

During this case, observe how the research process handles:

- **Traceability and rationale:** whether claims and decisions can be followed
  to their motivating Question, relevant evidence, assumptions, and stated
  rationale, including alternatives and uncertainty where relevant.
- **Uncertainty and provenance:** whether reported observations, assumptions,
  unknowns, and evidence from reproducible experiments remain distinguishable
  as the work progresses.
- **Negative or inconclusive outcomes:** whether unsupported candidates,
  failures, and inconclusive findings can be retained with their reasoning
  rather than omitted or recast as positive results.
- **Research-stage separation and reproducibility:** whether Questions,
  falsifiable Hypotheses, repeatable Experiments, and resulting Evidence are
  kept distinct, and whether an Experiment's method and assumptions allow its
  Evidence to be understood and reproduced.

These are qualitative dimensions to observe in this pilot, grounded in the
research methodology and existing artifact conventions. They are not approved
metrics, pass/fail criteria, or evidence that the process is generally
repeatable. How observations will be recorded and evaluated remains open.

## Related but Independent Questions

1. Which mechanisms, if any, could explain identified behavior and predict its regimes?
2. Can a separately specified candidate strategy exploit any identified
   behavior after trading costs? Strategy performance is distinct from
   evidence that the underlying behavior exists.
3. How robust and stable are the empirical behavior and any candidate
   strategy results across the three pairs, periods, and relevant conditions?
   The applicable scope and evaluation criteria remain to be established.

## Evidence Distinctions

- Empirical evidence for conditional mean-reverting behavior does not by
  itself establish that a strategy can exploit it.
- Evidence and conclusions MUST remain distinguishable by currency pair where
  applicable. A result for one pair MUST NOT be generalized to another pair
  or to all three without supporting evidence.
- A candidate strategy's performance after trading costs is a separate
  question from the presence of the behavior.
- Robustness and stability evidence must be interpreted separately from an
  initial result or candidate strategy outcome; the relevant evaluation scope
  and criteria remain unresolved.
- Evidence about this investigation's process quality is a pilot observation
  about one case, not evidence that the process is generally repeatable.

## Scope

- Instruments: AUDCAD, AUDNZD, and NZDCAD.
- Evidence and conclusions are considered separately by pair where applicable;
  the presence of all three pairs in scope does not presume common behavior.
- Initial observation: models reportedly created in 2023 and rechecked through
  2026; the exact periods remain to be established.
- Focus: evaluating whether evidence supports a candidate trading opportunity
  and piloting the research process used to investigate it.
- This artifact does not establish a trading recommendation, profitability,
  causal explanation, or general repeatability of the research process.
- Strategy performance after costs and robustness or stability remain
  distinct questions requiring their own evidence.

## Open Clarifications

1. What were the exact rules, parameter ranges, and number of variants tested?
2. Which data source, bid/ask convention, timeframes, and date ranges were
   used?
3. How were in-sample, validation, and out-of-sample periods separated?
4. Which costs and execution assumptions were included?
5. What result records, source files, or platform projects can be preserved?
6. What observable economic mechanism is currently suspected?
7. What evidence or criteria, if any, would warrant further strategy development?
8. Which process dimensions and records will inform this single-case pilot?
9. What additional cases would be needed before making a broader repeatability claim?
10. How will pilot observations be recorded and evaluated without predefined metrics or pass/fail criteria?

---

# Rationale

The reported results are useful starting information, but neither an observed
backtest nor a later recheck establishes a trading opportunity. Separating
evidence about market behavior, candidate strategy performance, robustness,
and the research-process pilot prevents one favorable result or one case from
being treated as proof of the others. Negative findings may reject an
unsupported opportunity or expose shortcomings in the process.

---

# Relationships

- depends-on: governance/templates/question-observation.md (ART-QUESTION-OBSERVATION)
- derives-from: research/003-research-methodology.md (research-003)
- related-to: research/001-problem-definition.md (research-001)
- related-to: research/002-edge.md (research-002)

---

# References

> None.

---

# Representations

- Markdown

---

# Constraints

- This artifact MUST preserve the original researcher input.
- User-reported results MUST NOT be treated as verified Project Zero evidence.
- The artifact MUST NOT claim that mean reversion, an economic mechanism, or a
  profitable strategy has been established.
- The artifact MUST distinguish evidence about a candidate opportunity from
  evidence about the research process. A single pilot MUST NOT be represented
  as establishing general process repeatability.
- Evidence and conclusions MUST remain distinguishable by currency pair where
  applicable. Findings for one pair MUST NOT be generalized to another pair
  without supporting evidence.
- Any later hypothesis MUST preserve the distinction between the primary and
  related independent questions.

---

# Review

Review this artifact after the open clarifications are answered and before a
Draft → Review transition. Any empirical result produced afterward must be
preserved as Evidence originating from a reproducible experiment.

---

# Revision History

| Version | Date | Summary |
| ------- | ---- | ------- |
| 1.0 | 2026-09-27 | First manual Question / Observation workflow result. |
| 1.1 | 2026-10-28 | Reframed the trading objective and added a distinct, bounded research-process pilot objective. |
| 1.2 | 2026-10-28 | Clarified candidate-opportunity meaning, pilot observation dimensions, and pair-level conclusions. |
