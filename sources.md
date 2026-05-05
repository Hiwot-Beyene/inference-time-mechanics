## Canonical sources (partner explainer)

These are the external write-ups his answer leaned on for **prefill vs decode**, **TTFT/TPOT**, and **GPU-bound vs memory-bound** intuition—matching the closing **Sources** block in [`example_explainer.md`](example_explainer.md).

1. **Mastering LLM Inference — GPU Fundamentals** (Vamshi Raminedi)  
   https://medium.com/@vamshire/mastering-llm-inference-a-deep-dive-into-gpu-fundamentals-d50e990c6e36

2. **LLM Inference Benchmarking — Measure What Matters** (DigitalOcean)  
   https://www.digitalocean.com/blog/llm-inference-benchmarking

3. **DistServe: Prefill–Decode Introduction** (Aditya Shridhar Puranik)  
   https://adityashrishpuranik.com/writing/dist-serve-1-prefill-decode-introduction

## Portfolio artifacts (my question + grounding commit)

Pointers from [`question.md`](question.md) §6 and the planned edit in [`grounding_commit.md`](grounding_commit.md)—where **`cost_pareto`** / **`ms_per_pair_mean`** must be read as a **two-phase** mix once TTFT/TPOT columns exist:

- [`tenacious-bench/reports/model_card.md`](tenacious-bench/reports/model_card.md) — **Held-out evaluation** → **`cost_pareto`**
- [`tenacious-bench/scripts/run_sealed_ablation.py`](tenacious-bench/scripts/run_sealed_ablation.py) — per-pair generation loop; target for **`prompt_tokens`**, **`ttft_ms`**, **`tpot_ms`**, **`e2e_ms`**
- Built task JSONL — **`input_context`** (brief, bench, thread, optional snapshot) as the **prompt-growth** knob in sweeps

## Tools and patterns (what I will actually run)

- **First-token vs rest-of-decode timing** — custom Hugging Face **`TextStreamer`** subclass (his `TimedStreamer` sketch): **`ttft`** = time to first emitted token; **`tpot`** ≈ \((e2e - ttft) / \max(n_{out}-1,1)\); log with **`prompt_tokens`**, **`completion_tokens`**, **`e2e_ms`** on each pair (same schema spirit as the code block in [`example_explainer.md`](example_explainer.md)).
- **Optional** — **`torch.profiler`** / CUDA trace to sanity-check kernel phases beyond wall clocks.
- **If prefill dominates** — **prefix caching**: prefill shared system prefix once, pass **`past_key_values`** into **`generate()`** for task-specific tails (pairwise harness with a long shared instruction).
