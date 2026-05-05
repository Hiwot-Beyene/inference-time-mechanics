1/6
My sealed pairwise eval reports **`ms_per_pair_mean`** in **`cost_pareto`** — and completion length is basically flat across arms — so why does it still feel like a black box when I fatten **`input_context`**?

I needed one operational story: where does wall time actually go inside Hugging Face **`generate()`**?

2/6
One aggregate number (**e2e ms per pair**) hides the bottleneck.

For long prompts + bounded completions (preference scoring, eval loops), you have to split **prefill vs decode** or you’ll tune the wrong knob — and you can’t defend **`cost_pareto`** rows as “compute” vs “memory” vs “phase.”

3/6
**`generate()`** is two phases:

- **Prefill:** one forward over the full prompt, **KV cache** filled for every input token, then the **first** output token.
- **Decode:** each new token = another forward that **extends** KV and emits one token.

Practical mapping on wall clocks:
**TTFT** ≈ prefill (+ framework overhead to first token).
**TPOT** ≈ decode (roughly the rest of e2e per generated token).

4/6
How to measure it in my harness (same idea as a **`TextStreamer`** timer):

- Timestamp **before** **`model.generate()`**
- Timestamp **on first emitted token** (streamer callback)
- Timestamp **after** generation ends

Per pair, log **`prompt_tokens`**, **`completion_tokens`**, **`ttft_ms`**, **`tpot_ms`**, **`e2e_ms`** — that’s the rerun recipe from the explainer, wired into **`run_sealed_ablation.py`** in my grounding commit.

5/6
When **prompt tokens** go up and **completion length** stays ~fixed (my **`cost_pareto`** shape):

Usually **TTFT** climbs fastest; **TPOT** is flatter or only creeps.

So the slowdown is mostly **prefill attention / KV for the prefix**, not “decode got mysteriously slower.”

6/6
How to **prove** it + what I ship:

Run **three or more** prompt lengths (stress **`input_context`**), plot **TTFT vs prompt_tokens** vs **TPOT vs prompt_tokens**.

If TTFT scales up while TPOT stays tame, prefill dominates — and **`ms_per_pair_mean`** was always mixing both phases.

**Fix** for shared system text: **prefix caching** — prefill the shared prefix once, reuse **`past_key_values`** on task-specific tails.

**Portfolio:** tighten **`model_card.md`** so **`cost_pareto`** says that explicitly and points at the new columns.
