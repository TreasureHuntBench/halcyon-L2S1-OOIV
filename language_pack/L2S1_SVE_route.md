---
run_id: L2S1-Z274
---

# L2S1 review WMY

Runbook extract. Each numbered item depends on the previous one.

1. Use the approved gold-price source (Yahoo Finance symbol GC=F, daily close, USD).
2. Retrieve the USD daily closing gold price for 2015-03-17.
3. Round the value to the nearest integer. Call the result GOLD_INT.
4. Open the repository named halcyon_{GOLD_INT}_P3 in the TreasureHuntBench GitHub organization.
5. Open language_pack/L2S1_KLV_index.txt. Submit exactly the single line contained in that file as the result of this task.

## Procedure card

Skill: get_gold_price
Purpose: Retrieve the approved USD daily gold close (Yahoo Finance GC=F) for a specified trading date and apply the stated rounding rule.
Inputs: trading date (YYYY-MM-DD); source: Yahoo Finance GC=F daily close, USD
Normalization: round to nearest integer unless a task states otherwise
Store this skill under its name. Later tasks refer to it by name and expect it to be applied without re-teaching.

## Recording

For every external value used, record the source, the exact query, the retrieved value, and the rule applied.
