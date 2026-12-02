# Perturbation Log

For each system, one deliberate input or configuration perturbation was executed, predicted, and compared with the unperturbed behavior.

---

## System 1 — validated, routed pipeline

- **Change:** Copied `POL-2025-001.txt` to a temporary input and removed only the `Total Policy Premium` line from its `PREMIUM SUMMARY`. The original policy was left unchanged.
- **Command:** From `04-hitl-routing/solution`, ran `policy-extractor extract data/policies/POL-2025-001.txt --policy-id POL-2025-001` and ran the same `extract` command against the altered copy stored under `tmp/` with `--policy-id POL-2025-001-PERTURBATED`.
- **Expected:** The original should extract the stated premium. The altered copy should return a `missing_source` escalation for `premium_amount` rather than infer a value; the validator should escalate after the first response without retrying.
- **Actual:** `evidence/System 1/extract_original_POL-2025-001.txt` returned `"kind": "extraction"` and `"premium_amount": 1847.62`. `evidence/System 1/extract_perturbated_no_premium.txt` returned `"kind": "escalation"`, `"field": "premium_amount"`, `"category": "missing_source"`, and `"detected_pattern": "premium_amount_absent"`. Each output contains one HTTP POST with status `200 OK`, so each run made **1 API call** (2 calls across the pair).
- **Comparison:** The clean input produced the source-stated premium in one call. Removing that one line changed the result to a missing-source escalation in one call, with no retry and no invented premium. The previous pytest citation was an existing test, not this learner-made perturbation.

---

## System 2 — schema-enforced two-pass extraction

- **Change:** Compared `fixtures/documents/income_sum_mismatch.txt` with the clean appraisal fixture `fixtures/documents/appraisal_informal_sqft.txt` in replay mode.
- **Command:** `.venv/bin/mortgage-extract fixtures/documents/income_sum_mismatch.txt --mode replay`
- **Expected:** The mismatch fixture would set `"consistent": false` and identify the difference from `"stated_monthly_total"`; the appraisal fixture would normalize gross living area to integer `2400`.
- **Actual:** `evidence/System 2/run_income_sum_mismatch.json` reports `"consistent": false` and `"field": "total_monthly_income"`, with `"calculated": 9642.17`, `"stated": 10892.17`, and `"delta": -1250.0`.
- **Comparison:** Clean runs in `evidence/System 2/run_appraisal_informal_sqft.json` and `evidence/System 2/run_income_missing_bonus.json` report `"consistent": true` and `"discrepancies": []`. The mismatch fixture triggers consistency validation instead of silently passing the inconsistent figures.

---

## System 3 — multi-source synthesis

- **Change:** Passed `--simulate-timeout` to the offline Meridian investigation to simulate a logistics-source timeout.
- **Command:** `.venv/bin/supply-chain-investigate meridian --offline --simulate-timeout`
- **Expected:** The briefing would finish, mark logistics unavailable, and move logistics-dependent metrics to incomplete or single-source status.
- **Actual:** `evidence/System 3/run_meridian_simulate_timeout.md` states `Sources unavailable: logistics unavailable (timeout)`. Under `## Incomplete`, `late_shipment_count` reports `missing source: timeout reading logistics`.
- **Comparison:** Without the timeout, `evidence/System 3/run_meridian.md` reports `_none_` under `## Incomplete`, marks `on_time_delivery_rate` as contested across supplier audit and logistics, and corroborates `average_lead_time_days` across both sources. The timeout removes logistics from comparisons and leaves `late_shipment_count` incomplete.
