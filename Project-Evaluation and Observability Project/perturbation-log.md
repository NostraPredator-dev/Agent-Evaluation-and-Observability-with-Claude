# Perturbation Log

For each system, one deliberate input or configuration perturbation was executed, predicted, and compared with the unperturbed behavior.

---

## System 1 — validated, routed pipeline

- **Change:** Ran `tests/test_us01_retry.py` to exercise null required fields and missing-source escalation behavior.
- **Command:** `.venv/bin/pytest tests/test_us01_retry.py -v`
- **Expected:** Null and missing-source cases would pass, halt immediately, and avoid silent acceptance or unbounded retries.
- **Actual:** `test_ac_01_04_missing_source_halts_immediately PASSED`; 14 tests passed in 3.09s. Output saved to `evidence/System 1/perturbation_retry.txt`.
- **Comparison:** This targeted run differs from the full `tests/test_us04_routing.py` routing baseline by isolating retry and missing-source escalation. It confirms a required missing source produces immediate halting.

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
