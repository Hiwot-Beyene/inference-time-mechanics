# Grounding commit

**Artifact:** [`tenacious-bench/scripts/run_sealed_ablation.py`](tenacious-bench/scripts/run_sealed_ablation.py) (per-pair timing and token logging alongside existing sealed-run metrics) and [`tenacious-bench/reports/model_card.md`](tenacious-bench/reports/model_card.md) (the `cost_pareto` / timing narrative that summarizes portfolio runs).

The edit wires the **prefill vs decode** story from [`example_explainer.md`](example_explainer.md) into the bench harness: each pair logs **prompt token count**, a **TTFT-style** interval (wall time until the first streamed chunk or first decode step, depending on what the client exposes), and a **decode / TPOT-style** split (remaining wall time divided by generated tokens, or an equivalent proxy), plus optional end-to-end ms. Those fields are written next to the existing row-level stats so reruns can show whether lengthening shared prefix mostly moves **prefill** (TTFT, KV footprint) or **decode** (TPOT) while completion length is held fixed. The model card’s `cost_pareto` blurb is tightened to say that aggregate `ms_per_pair_mean` mixes both phases and to point readers at the new columns when comparing prompt-rich vs lean tasks—so the portfolio story matches the measurement plan in [`question.md`](question.md).

# commit id and message

[tenacious-bench main pending] Sealed ablation: log prompt tokens, TTFT/TPOT proxies; clarify cost_pareto prefill vs decode
