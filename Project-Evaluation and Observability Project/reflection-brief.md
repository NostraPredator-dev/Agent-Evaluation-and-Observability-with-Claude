# Reflection Brief — Evaluation and Observability Capstone

**Name:** Hardik Chudasama
**Date:** 2026-12-02

> Ground every answer in your own run. When a question asks for a number, file name, or line, paste
> it from your artifacts—a reviewer should be able to find it. Answers that are correct in the
> abstract but cite nothing do not meet the bar. Keep it short and specific.

---

## 0. Environment

| Field | Value |
| --- | --- |
| OS & version | `Linux` (`workspace` container in `code-server`; see `environment.txt`) |
| Python version | `Python 3.13.0` (from `pytest.txt` header; also in `environment.txt`) |
| Date run | `2026-12-02` (see `environment.txt`) |
| Ran any system live? (which) | Yes — System 1 policy pipeline; reviewer model changed to `claude-sonnet-5` |

---

## 1. Validated, routed pipeline

| Evidence | Value |
| --- | --- |
| Passing test count | `48 passed in 14.39s` (`evidence/System 1/pytest.txt`) |
| Routing output file | `routing_decisions.json` (`evidence/System 1/run_data_policy_pipeline.json`) |
| auto_approve / human_review / spot_check counts | `1 / 6 / 2` (`evidence/System 1/run_data_policy_pipeline.json`) |

**1a. Retry boundary.** From your perturbation run (a required field removed), paste the escalation record. How many API calls did the system make, and why is retrying a futile case worse than escalating it?

> The perturbed run returned `"kind": "escalation"`, `"policy_id": "POL-2025-001-PERTURBATED"`, `"field": "premium_amount"`, `"category": "missing_source"`, and `"detected_pattern": "premium_amount_absent"` (`evidence/System 1/extract_perturbated_no_premium.txt`). The reason says the source does not contain the premium and that retry is futile.
>
> The perturbed and unperturbed runs each made **1 API call** (one successful HTTP POST each). The unperturbed policy extracted `"premium_amount": 1847.62` (`evidence/System 1/extract_original_POL-2025-001.txt`). Removing the only stated premium caused immediate escalation rather than a retry; retrying cannot recover information absent from the source and would waste tokens and latency.

**1b. Reading the router.** Pick one `human_review` record from your routing output. Which of the three signals (confidence, reviewer, integration) sent it to a human? If you had trusted the model's confidence alone, what would have happened?

> `"policy_id": "POL-2025-001", "decision": "human_review", "reason": "reviewer_disagreement=['coverage_limit', 'endorsements']"` (`routing_decisions.json`)
>
> The **reviewer** signal triggered `human_review`: `reviewer_disagreements=['coverage_limit', 'endorsements']`, while `fields_below_threshold=[]` and `integration_failures=[]` (`routing_decisions.json`). Trusting model confidence alone could have bypassed human review despite the independent reviewer finding conflicting fields.

**1c. Where the aggregate lies.** Run the calibration snippet. Quote the one cell whose accuracy lags its confidence, plus the overall figure. What does slicing by `policy_type x field` catch that a single number hides?

> `umbrella  exclusions      n=2 conf=0.93 acc=0.00 brier=0.865` and `OVERALL brier=0.291` (from your calibration output).
>
> Slicing by `policy_type x field` exposes severe failures on particular document/field combinations—such as `umbrella / exclusions` with `conf=0.93` and `acc=0.00`—that are diluted in the `OVERALL brier=0.291` aggregate by high-performing cells such as `auto / premium_amount` and `home / deductible`, both at `acc=1.00`.

---

## 2. Schema-enforced two-pass extraction

| Evidence | Value |
| --- | --- |
| Passing test count | `25 passed in 2.80s` (`evidence/System 2/pytest.txt`) |
| Document run | `fixtures/documents/income_sum_mismatch.txt` (`evidence/System 2/run_income_sum_mismatch.json`) |
| Classified type | `income` (`evidence/System 2/run_income_sum_mismatch.json` and `evidence/System 2/run_income_missing_bonus.json`) |

**2a. Two guarantees.** Paste your discrepancy-run output. Tool use already forces valid JSON, yet the validator still catches a bad sum. Why are these two different guarantees? Name one error each cannot catch.

> `"consistent": false`, `"field": "total_monthly_income"`, `"calculated": 9642.17`, `"stated": 10892.17`, `"delta": -1250.0` (`evidence/System 2/run_income_sum_mismatch.json`).
>
> Schema/tool-use enforcement guarantees structural syntax and field types: it produces JSON matching the schema. The consistency validator checks arithmetic relationships across extracted fields. Tool use cannot catch a `1250.0` discrepancy when the income lines and stated total are all valid numbers. An arithmetic check cannot catch an ungrounded or fabricated number that happens to sum correctly.

**2b. Refusing to fabricate.** Run on a document missing a field. Paste that field's output. Why `null` instead of an invented value? Point to the schema choice that allows it.

> `"bonus_monthly": null` (and `"bonus_ytd": null`, `"commission_monthly": null`, `"overtime_monthly": null`, `"other_monthly": null`, `"stated_monthly_total": null` in `evidence/System 2/run_income_missing_bonus.json`).
>
> Returning `null` prevents fabricating unstated income that could distort underwriting calculations. The schema permits nullable fields for values absent from the source rather than requiring a non-null fallback.

**2c. Normalization.** Quote one field where the source text and extracted value differ in format (`"approximately 2,400 sq ft"` -> `` `2400` ``). Why normalize at extraction time rather than downstream?

> `"gross_living_area_sqft": 2400` normalized from `"approximately 2,400 sq ft"` (`evidence/System 2/run_appraisal_informal_sqft.json`; `fixtures/documents/appraisal_informal_sqft.txt`).
>
> Normalizing during extraction gives every downstream consumer and validator one canonical numeric value (`2400`) instead of requiring each component to reparse approximate, comma-formatted text.

---

## 3. Multi-source synthesis

| Evidence | Value |
| --- | --- |
| Passing test count | `34 passed in 46.09s` (`evidence/System 3/pytest.txt`) |
| Briefing file | `evidence/System 3/run_meridian.md` (and `evidence/System 3/run_meridian_simulate_timeout.md`) |
| Section the conflict landed in | `## Contested` (`evidence/System 3/run_meridian.md`) |

**3a. Annotate, don't arbitrate.** Quote one conflicting-metric pair from your briefing - both values, sources, dates. Give one way a reader is better served by the preserved conflict than by a single reconciled number.

> In `evidence/System 3/run_meridian.md` under `## Contested` -> `### on_time_delivery_rate`: `95.0 percent - supplier_audit (as of 2026-04-10)` and `78.0 percent - logistics (as of 2026-04-05)`.
>
> Preserving both attributed figures lets a reviewer see that `logistics` reported `78.0 percent` earlier than `supplier_audit` reported `95.0 percent`. This prevents premature averaging or silent overwriting of an operational warning signal.

**3b. Source goes dark.** Run with `--simulate-timeout`. Paste the part of the briefing showing the failed source. How is "unreachable" handled differently from "nothing to report," and why does the run still finish?

> From `evidence/System 3/run_meridian_simulate_timeout.md`: `Sources unavailable: logistics unavailable (timeout)` and under `## Incomplete` -> `### late_shipment_count`: `- missing source: timeout reading logistics`.
>
> An unreachable/timed-out source is recorded explicitly as unavailable and is listed under `## Incomplete`, rather than being treated as zero or "nothing to report." The run still finishes because each source is handled independently: its timeout becomes an explicit gap while remaining evidence can be synthesized.

**3c. Dates as a guardrail.** Quote two claims about the same supplier with different dates. How does requiring a date stop a time difference from reading as a contradiction?

> In `evidence/System 3/run_meridian.md` under `## Contested` -> `### on_time_delivery_rate`: `95.0 percent - supplier_audit (as of 2026-04-10)` and `78.0 percent - logistics (as of 2026-04-05)`.
>
> Requiring an `as of <date>` timestamp distinguishes point-in-time snapshots and possible later updates from a disagreement among sources reporting the same period. It preserves the temporal context rather than treating every difference as contradictory.

---

## 4. Synthesis

**4a. One principle.** Name the single moment in your runs (system + artifact) where *evaluate the output, don't trust the model's word* most clearly caught something a trusting design would have shipped.

> In **System 2** (`evidence/System 2/run_income_sum_mismatch.json`), the consistency validator flagged `"consistent": false` with `"calculated": 9642.17`, `"stated": 10892.17`, and `"delta": -1250.0` on `"Marcus T. Hollingsworth"`'s income extraction—catching a `1250.0` arithmetic mismatch that raw schema-valid extraction alone would have passed.

**4b. Confidence != correctness.** Pick the system where this mattered most, and explain why using something you observed.

> This mattered most in **System 1**'s calibration output, where `umbrella / exclusions` showed `n=2 conf=0.93 acc=0.00 brier=0.865` while `OVERALL brier=0.291` looked moderate. High confidence (`0.93`) co-occurred with zero accuracy (`0.00`) on that specific slice, proving confidence scores cannot substitute for ground-truth accuracy checks per slice.

**4c. Apply it.** Describe a real workflow where an LLM pulls structured results from messy input. Which pattern - validated retry with escalation, independent review with deterministic routing, or provenance-preserving conflict annotation - would you reach for first, and what would you instrument to know when it broke?

> In a multi-source software/vendor onboarding or incident triage workflow pulling messy logs, tickets, and vendor reports, I would reach for **provenance-preserving conflict annotation** first, paired with deterministic checks on critical fields. I would instrument source-fetch timeout and error rates, schema and consistency validation failure rates, and per-slice accuracy versus confidence. These signals would expose silent degradation and high-confidence errors before they reach downstream decisions.
